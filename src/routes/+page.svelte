<script>
	import { redirect } from '@sveltejs/kit';

	// Redirect to /read on homepage load
	throw redirect(302, '/read');
</script>
