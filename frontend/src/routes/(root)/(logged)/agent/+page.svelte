<script lang="ts">
	import { JobService } from '$lib/gen'
	import { workspaceStore } from '$lib/stores'
	import { Bot, Send, User, Loader2, AlertCircle } from 'lucide-svelte'
	import { tick } from 'svelte'
	import { twMerge } from 'tailwind-merge'

	type Message = {
		role: 'user' | 'assistant'
		content: string
	}

	let messages: Message[] = $state([])
	let input = $state('')
	let loading = $state(false)
	let error = $state<string | null>(null)
	let messagesEl: HTMLDivElement | undefined = $state()

	async function scrollToBottom() {
		await tick()
		if (messagesEl) {
			messagesEl.scrollTop = messagesEl.scrollHeight
		}
	}

	async function send() {
		const text = input.trim()
		if (!text || loading) return

		const workspace = $workspaceStore
		if (!workspace) return

		input = ''
		error = null
		messages = [...messages, { role: 'user', content: text }]
		loading = true
		await scrollToBottom()

		try {
			// Run the agent script — it holds the full agentic loop internally,
			// so we hand it the conversation history and the new user turn.
			const jobId = await JobService.runScriptByPath({
				workspace,
				path: 'f/revenue-ops/agent',
				requestBody: {
					messages: messages.slice(0, -1), // history without the message we just appended
					userInput: text
				},
				skipPreprocessor: true
			})

			// Poll until the job completes (agent loop may run several tool turns internally).
			let result: any = null
			const maxAttempts = 150 // 5 minutes at 2s intervals
			for (let i = 0; i < maxAttempts; i++) {
				await new Promise((r) => setTimeout(r, 2000))
				const job = await JobService.getJob({
					workspace,
					id: jobId,
					noLogs: true,
					noCode: true
				})
				if (job.type === 'CompletedJob') {
					result = job
					break
				}
			}

			if (!result) {
				throw new Error('Agent job timed out after 5 minutes')
			}

			if (!result.success) {
				throw new Error(result.result?.error?.message ?? 'Agent job failed')
			}

			const agentResult: { response: string; messages: Message[] } = result.result
			// Use the full updated history from the agent (it includes tool turns)
			messages = agentResult.messages
		} catch (err: any) {
			error = err?.message ?? String(err)
			// Keep the user message visible so they can retry
		} finally {
			loading = false
			await scrollToBottom()
		}
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Enter' && !e.shiftKey) {
			e.preventDefault()
			send()
		}
	}
</script>

<div class="flex flex-col h-full min-h-0">
	<!-- Header -->
	<div class="flex items-center gap-3 border-b px-6 py-4 shrink-0">
		<Bot size={20} class="text-frost-500" />
		<h1 class="text-sm font-semibold">Revenue Ops Agent</h1>
		<span class="text-2xs text-secondary ml-1">Builds flows, scripts, and apps for you</span>
	</div>

	<!-- Messages -->
	<div
		bind:this={messagesEl}
		class="flex-1 overflow-y-auto px-6 py-4 space-y-4 min-h-0"
	>
		{#if messages.length === 0}
			<div class="flex flex-col items-center justify-center h-full gap-4 text-secondary">
				<Bot size={48} class="text-frost-400 opacity-50" />
				<div class="text-center">
					<p class="text-sm font-medium text-primary">What would you like to build?</p>
					<p class="text-xs mt-1 max-w-sm">
						Describe a flow, script, or app and the agent will create it using your existing
						integrations.
					</p>
				</div>
				<div class="grid grid-cols-1 gap-2 mt-2 w-full max-w-md">
					{#each [
						'Build a flow that queries Snowflake and pushes results to Salesforce',
						'Create an enrichment flow for a list of leads',
						'Show me what flows are already deployed'
					] as suggestion}
						<button
							class="text-left text-xs px-4 py-2 rounded border border-surface-selected bg-surface hover:bg-surface-hover text-secondary transition-colors"
							onclick={() => {
								input = suggestion
							}}
						>
							{suggestion}
						</button>
					{/each}
				</div>
			</div>
		{:else}
			{#each messages as msg (msg)}
				<div
					class={twMerge(
						'flex gap-3 max-w-3xl',
						msg.role === 'user' ? 'ml-auto flex-row-reverse' : ''
					)}
				>
					<div
						class={twMerge(
							'shrink-0 w-7 h-7 rounded-full flex items-center justify-center',
							msg.role === 'user'
								? 'bg-frost-500 text-white'
								: 'bg-surface-selected text-secondary'
						)}
					>
						{#if msg.role === 'user'}
							<User size={14} />
						{:else}
							<Bot size={14} />
						{/if}
					</div>
					<div
						class={twMerge(
							'rounded-xl px-4 py-3 text-sm leading-relaxed whitespace-pre-wrap max-w-[80%]',
							msg.role === 'user'
								? 'bg-frost-500 text-white rounded-tr-sm'
								: 'bg-surface-selected text-primary rounded-tl-sm'
						)}
					>
						{typeof msg.content === 'string' ? msg.content : JSON.stringify(msg.content, null, 2)}
					</div>
				</div>
			{/each}
			{#if loading}
				<div class="flex gap-3 max-w-3xl">
					<div
						class="shrink-0 w-7 h-7 rounded-full flex items-center justify-center bg-surface-selected text-secondary"
					>
						<Bot size={14} />
					</div>
					<div
						class="rounded-xl rounded-tl-sm px-4 py-3 bg-surface-selected text-secondary text-sm flex items-center gap-2"
					>
						<Loader2 size={14} class="animate-spin" />
						Thinking…
					</div>
				</div>
			{/if}
		{/if}

		{#if error}
			<div class="flex items-start gap-2 text-red-500 text-xs bg-red-50 dark:bg-red-900/20 rounded-lg px-4 py-3">
				<AlertCircle size={14} class="mt-0.5 shrink-0" />
				<span>{error}</span>
			</div>
		{/if}
	</div>

	<!-- Input -->
	<div class="shrink-0 border-t px-6 py-4">
		<div class="flex gap-3 items-end max-w-3xl mx-auto">
			<textarea
				bind:value={input}
				onkeydown={handleKeydown}
				placeholder="Describe what you want to build… (Enter to send, Shift+Enter for newline)"
				rows={3}
				disabled={loading}
				class={twMerge(
					'flex-1 resize-none rounded-lg border bg-surface px-3 py-2 text-sm',
					'focus:outline-none focus:ring-1 focus:ring-frost-500',
					'disabled:opacity-50 disabled:cursor-not-allowed',
					'placeholder:text-secondary/50'
				)}
			></textarea>
			<button
				onclick={send}
				disabled={!input.trim() || loading}
				class={twMerge(
					'shrink-0 rounded-lg p-2.5 transition-colors',
					'bg-frost-500 text-white hover:bg-frost-600',
					'disabled:opacity-40 disabled:cursor-not-allowed'
				)}
			>
				{#if loading}
					<Loader2 size={18} class="animate-spin" />
				{:else}
					<Send size={18} />
				{/if}
			</button>
		</div>
		<p class="text-2xs text-secondary text-center mt-2 max-w-3xl mx-auto">
			Powered by <code class="font-mono">f/revenue-ops/agent</code> — conversation resets on page reload
		</p>
	</div>
</div>
