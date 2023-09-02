<script lang="ts">
	const GitHubAvatar = 'https://avatars.githubusercontent.com/u/24505220?v=4';
</script>

<!-- Common component accross all pages -->
<nav class="bg-blue-500 text-white flex items-center justify-between p-4">
	<div class="hidden md:block" id="navContent">
		<a href="/">
			<img src={GitHubAvatar} alt="Logo" class="w-10 h-10 rounded-full mr-2" id="githubAvatar" />
		</a>
		<a href="/education">Education</a>
		<a href="/projects" class="ml-4 hover:bg-blue-600">Projects</a>
		<a href="/skills" class="ml-4 hover:bg-blue-600">Skills</a>
		<a href="/blog" class="ml-4 hover:bg-blue-600">Blog</a>
		<a href="/special" class="ml-4 hover:bg-blue-600">Special</a>
	</div>
	<!-- Hamburger menu goes here -->
</nav>

<style lang="postcss">
	/* make navbar to the center top of the page */
	nav {
		display: flex;
		/* make red border  */
		border: 0.4rem solid red;
		justify-content: center;
		align-items: center;
	}

	#navContent {
		display: flex;
		justify-content: space-between;

		/* align-items: center; */
	}

	#navContent a:link,
	a:visited {
		@apply font-bold font-mono;
		padding: 1rem 2rem;
		color: midnightblue;
		align-self: center;

		text-decoration: none;
		color: midnightblue;
		font-size: 1.8rem;

		display: inline-block;
		background-color: #ffffff;
		border-radius: 5px;
		transition: all 0.3s ease-in-out;
	}

	#navContent a:hover {
		background-color: #1a2b49b2;
		color: rgb(255, 227, 227);
	}

	#navContent a:first {
		align-self: flex-start;
	}

	#navContent #githubAvatar {
		max-height: 5rem;
	}
</style>
