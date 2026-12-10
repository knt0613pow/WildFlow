# WildFlow project page

The project page uses the author names and affiliation from the local arXiv-version manuscript. The arXiv button links to `https://arxiv.org/abs/2612.03881`; a local copy of the manuscript remains at `static/paper.pdf`.

The figure beneath the title comes from `WildFlow_arxiv_v1/source/0_teasor_v6.pdf`. The page displays `static/images/teaser.png`; clicking it opens the source vector figure at `static/images/teaser.pdf`.

The Method section displays the paper's pipeline figure from `WildFlow_arxiv_v1/source/3_overview_v5.pdf` as `static/images/pipeline.png`. The source vector figure is kept at `static/images/pipeline.pdf` and opens when the image is clicked.

## Video file naming

All four video groups use a horizontal carousel with circular left/right arrows. The casually captured group shows three clips at once on desktop, matching the DyCheck video carousel on the DROID-W project page. The wide pose, in-the-wild, and benchmark videos show one clip at a time, with arrows beside the video and native video controls for seeking. Each wide video restarts at 0 seconds when selected, including after cycling through the carousel. Author names link to their personal pages as on the DCF-3DGS page.

| Group | Source clip | Destination |
| --- | --- | --- |
| Casual capture | `backpack_v2.mov` | `static/videos/casual/backpack.mp4` |
| Casual capture | `cat_v2.mov` | `static/videos/casual/cat.mp4` |
| Casual capture | `dog_V2.mov` | `static/videos/casual/dog.mp4` |
| Casual capture | `teddy_v2.mov` | `static/videos/casual/teddy.mp4` |
| Casual capture | `Spin_v2.mov` | `static/videos/casual/spin.mp4` |
| Pose comparison | `f3:wr_pose.mov` | `static/videos/pose-comparison/f3-wr.mp4` |
| Pose comparison | `downtown2.mov` | `static/videos/pose-comparison/downtown2.mp4` |
| Pose comparison | `table2_pose.mov` | `static/videos/pose-comparison/table2.mp4` |
| In the wild | `youtube4.mov` | `static/videos/in-the-wild/youtube4.mp4` |
| In the wild | `youtube5.mov` | `static/videos/in-the-wild/youtube5.mp4` |
| In the wild | `youtube8.mov` | `static/videos/in-the-wild/youtube8.mp4` |
| Benchmark | `bonn.mov` | `static/videos/benchmark/bonn.mp4` |
| Benchmark | `wild.mov` | `static/videos/benchmark/wild.mp4` |

The benchmark MOV files were remuxed to MP4 with stream copy and `+faststart`; the H.264 video was not re-encoded. Only the MP4 files are included in the project page repository.

Older duplicate variants are omitted when a `_v2`/`_V2` clip exists. `X_video_*` supplementary submission videos are excluded. `downtown2_2x.mov` is omitted as an alternate version of the Downtown2 pose-comparison clip.

The `X_video_*` supplementary submission videos are excluded. Older duplicate variants are omitted when a `_v2`/`_V2` clip exists, and `downtown2_2x.mov` is omitted as an alternate version. The code link remains disabled until a public repository is available.
