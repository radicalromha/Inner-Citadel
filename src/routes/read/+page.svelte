<script>
	import { onMount } from 'svelte';
	import { supabase } from '$lib/supabase';
	
	let books = [];
	let bookName = '';
	let bookAuthor = '';
	let loading = false;
	
	// Load books from Supabase on mount
	onMount(async () => {
		await loadBooks();
	});
	
	async function loadBooks() {
		try {
			loading = true;
			const { data, error } = await supabase
				.from('books')
				.select('*')
				.order('created_at', { ascending: false });
			
			if (error) throw error;
			books = data || [];
		} catch (error) {
			console.error('Error loading books:', error);
		} finally {
			loading = false;
		}
	}
	
	async function addBook() {
		if (bookName.trim() && bookAuthor.trim()) {
			try {
				const { data, error } = await supabase
					.from('books')
					.insert([{ name: bookName.trim(), author: bookAuthor.trim() }])
					.select()
					.single();
				
				if (error) throw error;
				books = [data, ...books];
				bookName = '';
				bookAuthor = '';
			} catch (error) {
				console.error('Error adding book:', error);
				alert('Failed to add book. Please try again.');
			}
		}
	}
	
	async function deleteBook(bookId) {
		try {
			const { error } = await supabase
				.from('books')
				.delete()
				.eq('id', bookId);
			
			if (error) throw error;
			books = books.filter(book => book.id !== bookId);
		} catch (error) {
			console.error('Error deleting book:', error);
			alert('Failed to delete book. Please try again.');
		}
	}
	
	function handleKeydown(event) {
		if (event.key === 'Enter' && !event.shiftKey) {
			event.preventDefault();
			addBook();
		}
	}
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-2">Read</h1>
		<p class="text-gray-600 dark:text-gray-400">
			TBR books and articles
		</p>
	</header>

	<!-- Entry Form -->
	<form on:submit|preventDefault={addBook} class="flex gap-2 mb-6">
		<input
			type="text"
			bind:value={bookName}
			on:keydown={handleKeydown}
			placeholder="Title"
			class="flex-1 px-3 py-1.5 text-sm border border-gray-300 dark:border-gray-700 rounded bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-gray-500"
		/>
		<input
			type="text"
			bind:value={bookAuthor}
			on:keydown={handleKeydown}
			placeholder="Author"
			class="flex-1 px-3 py-1.5 text-sm border border-gray-300 dark:border-gray-700 rounded bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-gray-500"
		/>
		<button
			type="submit"
			class="px-4 py-1.5 text-sm bg-gray-900 dark:bg-white text-white dark:text-gray-900 rounded font-medium hover:bg-gray-800 dark:hover:bg-gray-100 transition-colors"
		>
			Add
		</button>
	</form>

	<!-- Books Grid -->
	<div class="mt-8">
		{#if books.length === 0}
			<p class="text-gray-500 dark:text-gray-400 italic">
				No books added yet. Start tracking your reading!
			</p>
		{:else}
			<div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4">
				{#each books as book}
					<div class="aspect-square bg-white dark:bg-gray-900 rounded-lg shadow-md border border-gray-200 dark:border-gray-800 p-4 flex flex-col justify-between hover:shadow-lg transition-shadow relative group">
						<button
							on:click={() => deleteBook(book.id)}
							class="absolute top-2 right-2 opacity-0 group-hover:opacity-100 transition-opacity text-gray-400 hover:text-red-500 text-sm"
							aria-label="Delete book"
						>
							×
						</button>
						<div class="flex-1 flex flex-col justify-center">
							<h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-2 line-clamp-2">
								{book.name}
							</h3>
							<p class="text-sm text-gray-600 dark:text-gray-400 line-clamp-2">
								{book.author}
							</p>
						</div>
					</div>
				{/each}
			</div>
		{/if}
	</div>
</div>

