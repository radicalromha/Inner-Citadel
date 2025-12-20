<script>
	import { onMount } from 'svelte';
	import { supabase } from '$lib/supabase';
	
	let thoughts = [];
	let thoughtText = '';
	let loading = false;
	
	// Load thoughts from Supabase on mount
	onMount(async () => {
		await loadThoughts();
	});
	
	async function loadThoughts() {
		try {
			loading = true;
			const { data, error } = await supabase
				.from('thoughts')
				.select('*')
				.order('date', { ascending: false });
			
			if (error) throw error;
			thoughts = data || [];
		} catch (error) {
			console.error('Error loading thoughts:', error);
		} finally {
			loading = false;
		}
	}
	
	async function addThought() {
		if (thoughtText.trim()) {
			try {
				const { data, error } = await supabase
					.from('thoughts')
					.insert([{ text: thoughtText.trim(), date: new Date().toISOString() }])
					.select()
					.single();
				
				if (error) throw error;
				thoughts = [data, ...thoughts];
				thoughtText = '';
			} catch (error) {
				console.error('Error adding thought:', error);
				alert('Failed to add thought. Please try again.');
			}
		}
	}
	
	async function deleteThought(thoughtId) {
		try {
			const { error } = await supabase
				.from('thoughts')
				.delete()
				.eq('id', thoughtId);
			
			if (error) throw error;
			thoughts = thoughts.filter(thought => thought.id !== thoughtId);
		} catch (error) {
			console.error('Error deleting thought:', error);
			alert('Failed to delete thought. Please try again.');
		}
	}
	
	function handleKeydown(event) {
		if (event.key === 'Enter' && !event.shiftKey) {
			event.preventDefault();
			addThought();
		}
	}
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-2">Thoughts</h1>
	</header>

	<!-- Entry Form -->
	<form on:submit|preventDefault={addThought} class="flex gap-2 mb-6">
		<input
			type="text"
			bind:value={thoughtText}
			on:keydown={handleKeydown}
			placeholder="Enter a thought, idea, or reflection..."
			class="flex-1 px-3 py-1.5 text-sm border border-gray-300 dark:border-gray-700 rounded bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-gray-500"
		/>
		<button
			type="submit"
			class="px-4 py-1.5 text-sm bg-gray-900 dark:bg-white text-white dark:text-gray-900 rounded font-medium hover:bg-gray-800 dark:hover:bg-gray-100 transition-colors"
		>
			Add
		</button>
	</form>

	<!-- Thoughts Grid -->
	<div class="mt-8">
		{#if thoughts.length === 0}
			<p class="text-gray-500 dark:text-gray-400 italic">
				No thoughts captured yet. Start documenting your ideas!
			</p>
		{:else}
			<div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4">
				{#each thoughts as thought}
					<div class="aspect-square bg-white dark:bg-gray-900 rounded-lg shadow-md border border-gray-200 dark:border-gray-800 p-4 flex flex-col justify-between hover:shadow-lg transition-shadow relative group">
						<button
							on:click={() => deleteThought(thought.id)}
							class="absolute top-2 right-2 opacity-0 group-hover:opacity-100 transition-opacity text-gray-400 hover:text-red-500 text-sm"
							aria-label="Delete thought"
						>
							×
						</button>
						<div class="flex-1 flex flex-col justify-center">
							<p class="text-sm text-gray-900 dark:text-white line-clamp-6">
								{thought.text}
							</p>
						</div>
					</div>
				{/each}
			</div>
		{/if}
	</div>
</div>

