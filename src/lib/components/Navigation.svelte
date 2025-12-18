<script>
	import { page } from '$app/stores';
	
	const navItems = [
		{ href: '/read', label: 'Read' },
		{ href: '/think', label: 'Think' },
		{ href: '/write', label: 'Write' }
	];
</script>

<nav class="bg-gray-50 dark:bg-gray-950">
	<div class="px-8 py-4">
		<div class="flex space-x-8">
			{#each navItems as item}
				{@const isActive = $page.url?.pathname === item.href}
				<a
					href={item.href}
					class="text-lg font-medium transition-colors duration-200 {isActive
						? 'text-gray-900 dark:text-white'
						: 'text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-white'}"
				>
					{item.label}
				</a>
			{/each}
		</div>
	</div>
</nav>

