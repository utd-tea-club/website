<script lang="ts">
	import { onMount } from 'svelte';
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';
	import defaultEvents from '$lib/data/events.js';
	import {
		fetchLiveEvents,
		sortEventsByRecency,
		type ClubEvent
	} from '$lib/utils/googleSheets';

	let allEvents = $state<ClubEvent[]>(sortEventsByRecency(defaultEvents as ClubEvent[]));

	const today = new Date();
	let currentYear = $state(today.getFullYear());
	let currentMonth = $state(today.getMonth()); // 0-indexed
	let selectedDay = $state<number | null>(null);

	const weekDays = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];

	const monthLabel = $derived(
		new Date(currentYear, currentMonth, 1).toLocaleString('en-US', {
			month: 'long',
			year: 'numeric'
		})
	);

	// Map events in the currently visible month by day-of-month (1..31)
	const eventsByDay = $derived.by(() => {
		const map = new Map<number, ClubEvent[]>();
		for (const event of allEvents) {
			const parsed = new Date(event.date);
			if (Number.isNaN(parsed.getTime())) continue;
			if (parsed.getFullYear() === currentYear && parsed.getMonth() === currentMonth) {
				const day = parsed.getDate();
				if (!map.has(day)) map.set(day, []);
				map.get(day)!.push(event);
			}
		}
		return map;
	});

	const monthEvents = $derived.by(() => {
		const list: { day: number; event: ClubEvent }[] = [];
		for (const [day, evs] of eventsByDay.entries()) {
			for (const event of evs) {
				list.push({ day, event });
			}
		}
		return list.sort((a, b) => a.day - b.day);
	});

	const calendarCells = $derived.by(() => {
		const firstDayOfWeek = new Date(currentYear, currentMonth, 1).getDay();
		const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate();
		const cells: (number | null)[] = [];
		for (let i = 0; i < firstDayOfWeek; i++) cells.push(null);
		for (let d = 1; d <= daysInMonth; d++) cells.push(d);
		while (cells.length % 7 !== 0) cells.push(null);
		return cells;
	});

	const selectedDayEvents = $derived(
		selectedDay ? eventsByDay.get(selectedDay) ?? [] : []
	);

	function prevMonth() {
		selectedDay = null;
		if (currentMonth === 0) {
			currentMonth = 11;
			currentYear -= 1;
		} else {
			currentMonth -= 1;
		}
	}

	function nextMonth() {
		selectedDay = null;
		if (currentMonth === 11) {
			currentMonth = 0;
			currentYear += 1;
		} else {
			currentMonth += 1;
		}
	}

	function goToToday() {
		currentYear = today.getFullYear();
		currentMonth = today.getMonth();
		selectedDay = today.getDate();
	}

	function isToday(day: number | null): boolean {
		return (
			day !== null &&
			currentYear === today.getFullYear() &&
			currentMonth === today.getMonth() &&
			day === today.getDate()
		);
	}

	onMount(async () => {
		allEvents = await fetchLiveEvents();
	});
</script>

<svelte:head>
	<title>Calendar - Chinese Tea Club at UT Dallas</title>
</svelte:head>

<Hero
	title="Calendar"
	subtitle="We meet every Wednesday from 1:00–3:00 PM, plus special tastings and campus events."
/>

<section class="container py-12 md:py-16 max-w-5xl">
	<!-- Calendar Card -->
	<div class="card-surface p-4 sm:p-8">
		<!-- Month Navigation Header -->
		<div class="flex flex-wrap items-center justify-between gap-4 pb-6 mb-6 border-b border-stone-200">
			<div class="flex items-center gap-3">
				<h2 class="text-2xl sm:text-3xl font-serif font-bold text-ink">{monthLabel}</h2>
				<button
					type="button"
					onclick={goToToday}
					class="text-xs font-semibold text-seal-red border border-seal-red/30 rounded-lg px-2.5 py-1 hover:bg-seal-red hover:text-white transition cursor-pointer"
				>
					Today
				</button>
			</div>

			<div class="flex items-center gap-2">
				<button
					type="button"
					onclick={prevMonth}
					aria-label="Previous month"
					class="rounded-lg border border-stone-300 bg-white px-3.5 py-1.5 text-sm font-medium text-ink hover:border-seal-red hover:text-seal-red transition cursor-pointer"
				>
					← Prev
				</button>
				<button
					type="button"
					onclick={nextMonth}
					aria-label="Next month"
					class="rounded-lg border border-stone-300 bg-white px-3.5 py-1.5 text-sm font-medium text-ink hover:border-seal-red hover:text-seal-red transition cursor-pointer"
				>
					Next →
				</button>
			</div>
		</div>

		<!-- Weekday Headers -->
		<div class="grid grid-cols-7 text-center text-xs font-semibold uppercase tracking-wider text-stone-500 mb-2">
			{#each weekDays as dayName}
				<div class="py-2 {dayName === 'Wed' ? 'text-seal-red' : ''}">{dayName}</div>
			{/each}
		</div>

		<!-- Calendar Days Grid -->
		<div class="grid grid-cols-7 gap-1.5 sm:gap-2">
			{#each calendarCells as day, idx}
				{@const dayEvents = day ? eventsByDay.get(day) ?? [] : []}
				{@const isWed = idx % 7 === 3}
				{@const selected = day !== null && selectedDay === day}

				{#if day !== null}
					<div
						role="button"
						tabindex="0"
						onclick={() => (selectedDay = selected ? null : day)}
						onkeydown={(e) => {
							if (e.key === 'Enter' || e.key === ' ') {
								e.preventDefault();
								selectedDay = selected ? null : day;
							}
						}}
						class="min-h-[4.5rem] sm:min-h-[6.5rem] rounded-xl border p-1.5 sm:p-2 text-left transition cursor-pointer flex flex-col {selected
							? 'border-seal-red bg-seal-red/[0.04] ring-1 ring-seal-red'
							: isToday(day)
								? 'border-tea-green bg-tea-green/[0.06]'
								: 'border-stone-200/80 bg-cream/40 hover:border-stone-300'}"
					>
						<div class="flex items-center justify-between mb-1">
							<span
								class="inline-flex items-center justify-center w-6 h-6 rounded-full text-xs font-semibold {isToday(day)
									? 'bg-tea-green text-white'
									: 'text-stone-700'}"
							>
								{day}
							</span>
							{#if isWed && dayEvents.length === 0}
								<span class="hidden sm:inline text-[10px] font-medium text-stone-400">Wed Tea</span>
							{/if}
						</div>

						<!-- Desktop Event Pills -->
						<div class="hidden sm:flex flex-col gap-1 overflow-hidden">
							{#each dayEvents as event (event.id)}
								<a
									href="{base}/events?id={encodeURIComponent(event.id)}"
									onclick={(e) => e.stopPropagation()}
									class="block truncate rounded-md bg-seal-red text-white px-1.5 py-0.5 text-[11px] font-medium hover:bg-seal-red-dark transition"
									title={event.title}
								>
									{event.title}
								</a>
							{/each}
						</div>

						<!-- Mobile Event Dots -->
						{#if dayEvents.length > 0}
							<div class="flex sm:hidden gap-1 mt-auto pt-1">
								{#each dayEvents as event (event.id)}
									<span class="w-2 h-2 rounded-full bg-seal-red"></span>
								{/each}
							</div>
						{/if}
					</div>
				{:else}
					<div class="min-h-[4.5rem] sm:min-h-[6.5rem] rounded-xl bg-stone-50/40"></div>
				{/if}
			{/each}
		</div>

		<!-- Legend -->
		<div class="flex flex-wrap items-center gap-5 pt-5 mt-5 border-t border-stone-200 text-xs text-stone-500">
			<div class="flex items-center gap-2">
				<span class="w-2.5 h-2.5 rounded-full bg-seal-red"></span>
				<span>Scheduled Event</span>
			</div>
			<div class="flex items-center gap-2">
				<span class="w-2.5 h-2.5 rounded-full bg-tea-green"></span>
				<span>Today</span>
			</div>
			<div class="ml-auto text-stone-500">
				Weekly meetings: Wednesdays 1:00–3:00 PM
			</div>
		</div>
	</div>

	<!-- Selected Day or Month Events Summary -->
	<div class="mt-8">
		{#if selectedDay !== null}
			<div class="flex items-center justify-between mb-4">
				<h3 class="text-xl font-serif font-bold text-ink">
					{new Date(currentYear, currentMonth, selectedDay).toLocaleDateString('en-US', {
						weekday: 'long',
						month: 'long',
						day: 'numeric'
					})}
				</h3>
				<button
					type="button"
					onclick={() => (selectedDay = null)}
					class="text-xs font-semibold text-seal-red hover:underline cursor-pointer"
				>
					Show all {monthLabel} events
				</button>
			</div>

			{#if selectedDayEvents.length > 0}
				<div class="space-y-3">
					{#each selectedDayEvents as event (event.id)}
						<a
							href="{base}/events?id={encodeURIComponent(event.id)}"
							class="card-surface p-5 flex items-center justify-between gap-4 hover:border-seal-red transition group"
						>
							<div>
								<span class="text-xs font-semibold uppercase tracking-wider text-seal-red">
									{event.time} &middot; {event.location}
								</span>
								<h4 class="text-lg font-serif font-bold text-ink group-hover:text-seal-red transition-colors">
									{event.title}
								</h4>
							</div>
							<span class="text-xs font-semibold text-seal-red flex-shrink-0">Details →</span>
						</a>
					{/each}
				</div>
			{:else}
				<p class="text-sm text-stone-500">
					No special events listed for this day.
					{#if new Date(currentYear, currentMonth, selectedDay).getDay() === 3}
						Check Discord or Instagram for our regular Wednesday 1:00–3:00 PM tea session!
					{/if}
				</p>
			{/if}
		{:else if monthEvents.length > 0}
			<h3 class="text-xl font-serif font-bold text-ink mb-4">Events in {monthLabel}</h3>
			<div class="space-y-3">
				{#each monthEvents as { event } (event.id)}
					<a
						href="{base}/events?id={encodeURIComponent(event.id)}"
						class="card-surface p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3 hover:border-seal-red transition group"
					>
						<div>
							<span class="text-xs font-semibold uppercase tracking-wider text-seal-red">
								{event.date} &middot; {event.time}
							</span>
							<h4 class="text-lg font-serif font-bold text-ink group-hover:text-seal-red transition-colors">
								{event.title}
							</h4>
							<p class="text-xs text-stone-500">{event.location}</p>
						</div>
						<span class="text-xs font-semibold text-seal-red flex-shrink-0">Details →</span>
					</a>
				{/each}
			</div>
		{:else}
			<p class="text-sm text-stone-500 text-center py-4">
				No events listed for {monthLabel} yet — use the arrows above to browse other months.
			</p>
		{/if}
	</div>
</section>
