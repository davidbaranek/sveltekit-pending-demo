<script lang="ts">
    import { useSearchParams } from "runed/kit";
    import { navigating } from "$app/state";
    import * as z from "zod";
    import { getPosts } from "$lib/data.remote";
    import Pagination from "./Pagination.svelte";

    const GetPostsQuery = z.object({
        page: z.coerce.number<number>().int().min(1).default(1),
        limit: z.coerce.number<number>().int().min(1).max(100).default(5),
    });

    const params = useSearchParams(GetPostsQuery);
    const page = $derived(params.page);
    const limit = $derived(params.limit);

    const { pagination, data } = $derived(await getPosts({ page, limit }));

    let loading = $derived($effect.pending() > 0);
</script>

{#if loading}
    <p>loading</p>
{:else}
    <div class="">
        <h2>Posts</h2>
        <p>
            <strong>Loading (during page change or refetch)?</strong>
            {loading}
        </p>
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Title</th>
                    <th>Date</th>
                </tr>
            </thead>
            <tbody>
                {#each data as post (post.id)}
                    <tr>
                        <td>{post.id}</td>
                        <td>{post.title}</td>
                        <td>{post.date}</td>
                    </tr>
                {/each}
            </tbody>
        </table>
    </div>
{/if}

<Pagination
    bind:page={params.page}
    bind:limit={params.limit}
    totalPages={pagination.totalPages}
    {loading}
/>
