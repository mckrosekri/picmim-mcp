# Week preview and credit estimate

## The preview

Show the week once, after the drafts exist, in the user's language and timezone. One block per post, in date order:

```
1. Tuesday 9 December, 09:30 - Instagram
   Caption: <the full caption, as it will be posted>
   Picture: <library photo, upload, stock photo, or "new image to make">
   Credits: <none, or the estimate for the new image>
```

Then one line for the total ("Estimated credits: none" or "about N credits for 2 new images"), one line saying these are drafts and nothing is scheduled, and the question: which posts to schedule, and when.

- Write the day name and date in the user's timezone, never a bare ISO string.
- A technical user may also want each draft's UUID or edit link; a small-business owner never sees IDs (customer voice in `picmim-essentials`).
- On `plan: free`, add how many of the month's posts are left once these are scheduled, when you know it.
- Show each post's real result, not your intention. If a draft could not be created, say so on that post.

## The credit estimate

- Strategy, captions, the preview, reads, polling and recovery cost no Picmim credits.
- Picmim charges credits for generating, editing or varying an image, page analysis, video analysis and caption videos. Library photos, stock photos and the user's own uploads are free.
- The server rounds each operation up to whole credits, so an estimate is a range, not a price. Count the images to make and say "about N credits, for M new images". Never invent a per-image price or print internal rates; with no basis for a number, say the images use AI credits and Picmim shows the exact amount afterwards.
- Ask for a clear yes before the first paid call. The remaining balance is shown in Picmim.
- After the paid work, report what ran from the results, not the estimate.
