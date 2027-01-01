---
layout: about
title: about
permalink: /
subtitle: Ph.D. Student at the <a href='https://pssg.cs.umd.edu/'>Parallel Software and Systems Group</a>, University of Maryland, College Park.

profile:
  align: right
  image: prof_pic.png
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Computer Science</p>
    <p>University of Maryland</p>
    <p>College Park, MD, US</p>
    <p>cunyang [at] umd.edu</p>

selected_papers: false # rendered at the end of this page instead, so that preprints can follow the selected papers
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Ph.D. student at the University of Maryland, College Park, advised by [Prof. Abhinav Bhatele](https://www.cs.umd.edu/~bhatele/) in the [Parallel Software and Systems Group (PSSG)](https://pssg.cs.umd.edu/). My current research focuses on MLSys, distributed training of GNNs, collective communication, performance variability, and GPU-accelerated scientific simulations.

Prior to joining UMD, I completed my Master's degree at the Institute of Computing Technology (ICT), University of Chinese Academy of Sciences, Beijing, China, in 2023, where I was advised by Prof. Haipeng Jia. During my time at ICT, I focused on irregular matrix multiplication, resulting in first-author publications in TPDS, ICPP, and HPCC.

My research interests include high-performance computing, parallel algorithms, and optimizing AI workloads for modern hardware. I have been honored with awards such as the National Scholarship of China and Outstanding Graduate of Beijing.

For additional details, please refer to my [full CV](/assets/pdf/CV_Cunyang_Wei_2027.pdf).

<div style="clear: both"></div>

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">selected publications</a></h2>

<div class="publications">
{% bibliography --group_by none --query @*[selected=true]* %}
</div>

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">preprints</a></h2>

<div class="publications">
{% bibliography --group_by none --query @*[abbr=arXiv]* %}
</div>
