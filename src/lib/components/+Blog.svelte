<script lang="ts">
    export let BlogTitle:string;
    export let BlogContent: string;
    export let BlogDate: Date;
</script>

<div>
    <h1>{BlogTitle}</h1>
    <p>{BlogContent}</p>
    <p>{BlogDate}</p>
</div>

