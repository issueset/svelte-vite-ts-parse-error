<script lang="ts">
function handleLinkUpdate(href?: string) {
  console.log("link click", href)
}
</script>

<div>
    <form
        onsubmit={(event) => {
        event.preventDefault()
        const target = event.target as HTMLFormElement | null
        const href: string| null|undefined = target?.querySelector('input')?.value?.trim()
        handleLinkUpdate(href)
        }}
    >
        <input/>
        <button type="submit">Submit</button>
    </form>
</div>
