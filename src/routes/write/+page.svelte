<script>
	import { onMount } from 'svelte';
	
	let writings = [];
	let showForm = false;
	let editingIndex = null;
	let title = '';
	let content = '';
	let viewingWriting = null;
	
	// Load writings from localStorage on mount
	onMount(() => {
		const stored = localStorage.getItem('writings');
		if (stored) {
			writings = JSON.parse(stored);
		}
	});
	
	function getWordCount(text) {
		return text.trim() ? text.trim().split(/\s+/).length : 0;
	}
	
	function formatDate(dateString) {
		const date = new Date(dateString);
		return date.toLocaleDateString('en-US', { 
			year: 'numeric', 
			month: 'long', 
			day: 'numeric'
		});
	}
	
	function formatTime(dateString) {
		const date = new Date(dateString);
		return date.toLocaleTimeString('en-US', {
			hour: 'numeric',
			minute: '2-digit'
		});
	}
	
	function openNewForm() {
		showForm = true;
		viewingWriting = null;
		editingIndex = null;
		title = '';
		content = '';
	}
	
	function openEditForm(index) {
		showForm = true;
		viewingWriting = null;
		editingIndex = index;
		title = writings[index].title;
		content = writings[index].content;
	}
	
	function viewWriting(index) {
		viewingWriting = index;
		showForm = false;
	}
	
	function cancelForm() {
		showForm = false;
		editingIndex = null;
		title = '';
		content = '';
	}
	
	function closeView() {
		viewingWriting = null;
	}
	
	function saveWriting() {
		if (title.trim() && content.trim()) {
			const wordCount = getWordCount(content);
			const writing = {
				title: title.trim(),
				content: content.trim(),
				wordCount,
				date: editingIndex !== null ? writings[editingIndex].date : new Date().toISOString(),
				updated: new Date().toISOString()
			};
			
			if (editingIndex !== null) {
				writings[editingIndex] = writing;
			} else {
				writings = [writing, ...writings];
			}
			
			localStorage.setItem('writings', JSON.stringify(writings));
			cancelForm();
		}
	}
	
	function deleteWriting(index) {
		if (confirm('Are you sure you want to delete this writing?')) {
			writings = writings.filter((_, i) => i !== index);
			localStorage.setItem('writings', JSON.stringify(writings));
			if (viewingWriting === index) {
				viewingWriting = null;
			}
		}
	}
	
	function getPreview(text, maxLength = 150) {
		if (text.length <= maxLength) return text;
		return text.substring(0, maxLength) + '...';
	}
	
	function getReadingTime(wordCount) {
		const wordsPerMinute = 200;
		const minutes = Math.ceil(wordCount / wordsPerMinute);
		return minutes === 1 ? '1 min read' : `${minutes} min read`;
	}
</script>

<div class="space-y-6">
	{#if viewingWriting !== null}
		<!-- Article View (Medium/Substack style) -->
		<article class="max-w-3xl mx-auto px-6 py-16">
			<div class="mb-8">
				<button
					on:click={closeView}
					class="text-gray-500 hover:text-gray-900 dark:hover:text-gray-100 mb-8 text-sm transition-colors"
				>
					← Back to writings
				</button>
				
				<h1 class="text-5xl font-bold text-gray-900 dark:text-white mb-6 leading-tight tracking-tight" style="font-family: Georgia, 'Times New Roman', serif;">
					{writings[viewingWriting].title}
				</h1>
				
				<div class="flex items-center gap-4 text-sm text-gray-500 dark:text-gray-400 mb-12">
					<span>{formatDate(writings[viewingWriting].date)}</span>
					<span>•</span>
					<span>{getReadingTime(writings[viewingWriting].wordCount)}</span>
					{#if writings[viewingWriting].updated !== writings[viewingWriting].date}
						<span>•</span>
						<span>Updated {formatDate(writings[viewingWriting].updated)}</span>
					{/if}
				</div>
			</div>
			
			<div class="prose prose-lg dark:prose-invert max-w-none" style="font-family: Georgia, 'Times New Roman', serif;">
				<div class="text-gray-800 dark:text-gray-200 whitespace-pre-wrap leading-relaxed text-lg" style="line-height: 1.8;">
					{writings[viewingWriting].content}
				</div>
			</div>
			
			<div class="mt-16 pt-8 border-t border-gray-200 dark:border-gray-800 flex gap-4">
				<button
					on:click={() => openEditForm(viewingWriting)}
					class="px-4 py-2 text-sm text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-100 transition-colors"
				>
					Edit
				</button>
				<button
					on:click={() => deleteWriting(viewingWriting)}
					class="px-4 py-2 text-sm text-red-600 dark:text-red-400 hover:text-red-700 dark:hover:text-red-300 transition-colors"
				>
					Delete
				</button>
			</div>
		</article>
	{:else if showForm}
		<!-- Editor View -->
		<div class="max-w-4xl mx-auto px-6 py-12">
			<div class="mb-8">
				<button
					on:click={cancelForm}
					class="text-gray-500 hover:text-gray-900 dark:hover:text-gray-100 mb-8 text-sm transition-colors"
				>
					← Cancel
				</button>
			</div>
			
			<div class="space-y-8">
				<input
					id="writing-title"
					type="text"
					bind:value={title}
					placeholder="Title"
					class="w-full text-5xl font-bold text-gray-900 dark:text-white bg-transparent border-none outline-none placeholder-gray-400 dark:placeholder-gray-600 leading-tight tracking-tight"
					style="font-family: Georgia, 'Times New Roman', serif;"
				/>
				
				<div class="flex items-center justify-between text-sm text-gray-500 dark:text-gray-400">
					<span>{getWordCount(content)} words</span>
					<span>{getReadingTime(getWordCount(content))}</span>
				</div>
				
				<textarea
					id="writing-content"
					bind:value={content}
					placeholder="Start writing..."
					rows="20"
					class="w-full text-lg text-gray-800 dark:text-gray-200 bg-transparent border-none outline-none resize-none placeholder-gray-400 dark:placeholder-gray-600 leading-relaxed"
					style="font-family: Georgia, 'Times New Roman', serif; line-height: 1.8;"
				></textarea>
				
				<div class="flex gap-4 pt-8 border-t border-gray-200 dark:border-gray-800">
					<button
						on:click={cancelForm}
						class="px-6 py-2.5 text-sm text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-100 transition-colors"
					>
						Cancel
					</button>
					<button
						on:click={saveWriting}
						disabled={!title.trim() || !content.trim()}
						class="px-6 py-2.5 text-sm bg-gray-900 dark:bg-white text-white dark:text-gray-900 font-medium hover:bg-gray-800 dark:hover:bg-gray-100 transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
					>
						{editingIndex !== null ? 'Update' : 'Publish'}
					</button>
				</div>
			</div>
		</div>
	{:else}
		<header>
			<h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-2">Write</h1>
			<p class="text-gray-600 dark:text-gray-400">
				Written works
			</p>
		</header>

		<!-- List View -->
		<div class="mt-8">
			<div class="flex items-center justify-between mb-8">
				<div></div>
				<button
					on:click={openNewForm}
					class="px-6 py-2.5 text-sm bg-gray-900 dark:bg-white text-white dark:text-gray-900 font-medium hover:bg-gray-800 dark:hover:bg-gray-100 transition-colors"
				>
					New Piece
				</button>
			</div>
			
			{#if writings.length === 0}
				<div class="text-center py-24">
					<p class="text-gray-400 dark:text-gray-500 text-lg mb-4">
						Nothin yet
					</p>
					<button
						on:click={openNewForm}
						class="text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-100 underline"
					>
						Start writing
					</button>
				</div>
			{:else}
				<div class="space-y-12">
					{#each writings as writing, index}
						<article class="group">
							<div
								role="button"
								tabindex="0"
								on:click={() => viewWriting(index)}
								on:keydown={(e) => e.key === 'Enter' && viewWriting(index)}
								class="cursor-pointer focus:outline-none focus:ring-2 focus:ring-gray-300 dark:focus:ring-gray-700 rounded"
							>
								<div class="flex items-start justify-between gap-8">
									<div class="flex-1">
										<h2 class="text-2xl font-bold text-gray-900 dark:text-white mb-3 hover:text-gray-600 dark:hover:text-gray-300 transition-colors" style="font-family: Georgia, 'Times New Roman', serif;">
											{writing.title}
										</h2>
										
										<p class="text-gray-600 dark:text-gray-400 mb-4 leading-relaxed">
											{getPreview(writing.content)}
										</p>
										
										<div class="flex items-center gap-4 text-sm text-gray-500 dark:text-gray-400">
											<span>{formatDate(writing.date)}</span>
											<span>•</span>
											<span>{getReadingTime(writing.wordCount)}</span>
										</div>
									</div>
									
									<div class="flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
										<button
											type="button"
											on:click|stopPropagation={() => openEditForm(index)}
											class="px-3 py-1.5 text-xs text-gray-500 hover:text-gray-900 dark:hover:text-gray-100 transition-colors"
										>
											Edit
										</button>
										<button
											type="button"
											on:click|stopPropagation={() => deleteWriting(index)}
											class="px-3 py-1.5 text-xs text-red-500 hover:text-red-700 dark:hover:text-red-400 transition-colors"
										>
											Delete
										</button>
									</div>
								</div>
							</div>
						</article>
					{/each}
				</div>
			{/if}
		</div>
	{/if}
</div>

