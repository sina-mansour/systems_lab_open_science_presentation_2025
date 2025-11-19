---
# Options: 'default', 'seriph', 'apple-basic'
# theme: seriph
theme: ./theme #customized ejected seriph theme
themeConfig:
  primary: '#0097a7'
  darkMode: false
# background image
background: /header.jpg
# some information about your slides (markdown enabled)
title: "Open Science in Academia; Practical Steps To Get Started"
info: |
  ## Slides for the Systems Neuropsychiatry Lab Meeting
  Open Science in Academia; Practical Steps To Get Started
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
transitionDuration: 2000
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
katex: true
# favicon, can be a local file path or URL
favicon: "/favicon.ico"

# SEO meta tags
seoMeta:
  ogTitle: "Open Science in Academia; Practical Steps To Get Started"
  ogDescription: Presentation Slides for the Systems Neuropsychiatry Lab Meeting
  # ogImage: https://sina-mansour.github.io/systems_lab_open_science_presentation_2025/assets/slides.png
  # ogUrl: https://sina-mansour.github.io/systems_lab_open_science_presentation_2025/
  twitterCard: summary_large_image
  twitterTitle: "Open Science in Academia; Practical Steps To Get Started"
  twitterDescription: Presentation Slides for the Systems Neuropsychiatry Lab Meeting
  # twitterImage: https://sina-mansour.github.io/systems_lab_open_science_presentation_2025/assets/slides.png
  twitterSite: Sina_Mansour_L
  twitterUrl: https://sina-mansour.github.io/systems_lab_open_science_presentation_2025/
---

# Open Science in Academia;
## **Practical Steps To Get Started**

*Presentation slides for the Systems Neuropsychiatry Lab Meeting*

<div class="abs-br m-6 text-xl">
  <a href="https://sina-mansour.github.io/" target="_blank" class="slidev-icon-btn">
    <carbon:user-avatar-filled />
  </a>
  <a href="https://github.com/sina-mansour" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<div class="abs-bl m-6 flex items-center gap-2">
  <img src="./assets/Avatar_v1.png" alt="Avatar photo" width="80">
  <div>
    <div class="text-4 text-left">Sina Mansour L.</div>
    <div class="text-2 text-left italic">National University of Singapore & The University of Melbourne</div>
    <div class="text-2 text-left italic"><carbon:email /> sina.mansour.lakouraj@gmail.com</div>
  </div>
</div>

<div class="abs-tr m-6 text-sm">
  <carbon:calendar /> Nov. 20. 2025
</div>


---
layout: default
transition: slow-fade
---

# Disclosure

<ul class="text-6 w-full" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-4">
    <div class="text-cyan-500" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>I hold a positive bias toward Open Science, which I view as promoting better scientific practices. My hope is that by the end of this presentation, you'll also be one step closer to being biased! 😉</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# Overview

<ul class="text-6" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>🔬 What is Open Science and Why it Matters</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>🏛️ Three Pillars of Open Science</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>📄 Open Papers</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>🗄️ Open Data</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="[5,6]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>💻 Open Code & Reproducible Workflows</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="7">
    <div class="text-cyan-500" v-click="7" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>✨ Concluding Remarks</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🔬 Open Science

🔍 What is Open Science?

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>The set of research practices that make the <span class="font-italic">process and products</span> of science <span class="font-semibold">transparent, accessible, and reusable </span> by others.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div class="font-semibold">Key Principles:</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <ul class="ml-16">
      <li class="pb-2"><span class="font-semibold">Transparency</span><span v-click="4">: Methods, analyses, and decisions are visible and inspectable.</span></li>
      <li class="pb-2"><span class="font-semibold">Accessibility</span><span v-click="5">: Publications, data, and code are openly available whenever possible.</span></li>
      <li class="pb-2"><span class="font-semibold">Reproducibility</span><span v-click="6">: Others can independently verify and replicate results.</span></li>
      <li class="pb-2"><span class="font-semibold">Collaboration</span><span v-click="7">: Knowledge is shared to foster inclusion and collective progress.</span></li>
      <li class="pb-2"><span class="font-semibold">Equity</span><span v-click="8">: Access findings/outputs is not limited by institutional or financial barriers.</span></li>
    </ul>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🔬 Open Science

🤨 Why it matters?

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Science builds on science, without openness, findings cannot be verified or trusted.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Credibility</b></div>
    <div class="italic border-l-4 pl-4 border-gray-400 text-gray-600">
      “The authors of research papers have no obligation to share their data and code, and <span class="text-rose-500">I have no obligation to believe anything they write.</span>”  
      <br />— Andrew Gelman, professor of statistics at Columbia University
    </div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>In neuroimaging research, where findings often result from complex data processing pipelines, reproducibility is virtually impossible without open science practices.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="4" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open science makes research <b>more reusable</b>, <b>more citable</b>, and <b>more impactful</b>.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🔬 Open Science

🚩 Let's Start

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Now that we agree on why open science matters...</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="2" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>...let's discuss <b>practical ways to improve openness</b> in different aspects of research.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🔬 Open Science

🏛️ Three Pillars of Open Science

<ul class="text-5 w-4/5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2">
    <div class="text-cyan-500" v-click="[0,1]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open science practices can be roughly categorized into three groups:</div>
  </li>
  <li class="flex gap-2 pb-2">
    <ul class="ml-16">
      <li class="pb-2" v-click="1"><span class="font-semibold">Open Papers</span>: Making research articles freely accessible to all.</li>
      <li class="pb-2" v-click="2"><span class="font-semibold">Open Data</span>: Sharing research data (and derivatives) according to FAIR principles.</li>
      <li class="pb-2" v-click="3"><span class="font-semibold">Open Code & Reproducible Workflows</span>: Providing analysis scripts and workflows to enable replication of results and analytical transparency.</li>
    </ul>
  </li>
</ul>

<img src="./assets/pillars.png" class="absolute top-3/6 left-6/7 -translate-x-1/2 -translate-y-1/2 w-1/5 rounded-lg shadow-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 📄 Open Papers

📖 How to make your papers openly accessible?

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>This is often the first step to making your research more accessible and impactful.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open publishing aims to make scientific communication faster, more transparent, and accessible to everyone.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <ul class="ml-16">
      <li class="pb-2" v-click="3"><span class="font-semibold">Preprints</span>: Early version of a research paper shared publicly before peer review.</li>
      <li class="pb-2" v-click="4"><span class="font-semibold">Open Access Articles</span>: Is the final research article freely available to everyone?</li>
      <li class="pb-2" v-click="5"><span class="font-semibold">Pre-registrations / Registered Reports</span>: Outlining research plans before data collection and analysis to reduce bias.</li>
    </ul>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 📄 Open Papers

📃 Preprints

<ul class="text-5 w-100" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Manuscripts can be shared before peer review to increase visibility.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Commonly shared on platforms like <b>arXiv</b>, <b>bioRxiv</b>, and <b>medRxiv</b>.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Widely accepted across neuroscience and neuroimaging journals.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="4" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Benefits</b>: Rapid dissemination and feedback, establishing priority, and showing productivity.</div>
  </li>
</ul>

<img src="./assets/preprint.png" class="absolute top-4/7 left-5/7 -translate-x-1/2 -translate-y-1/2 w-3/6 rounded-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 📄 Open Papers

📃 Open Access (OA) Publishing

<ul class="text-5 w-170" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Publishing the final research article freely for everyone to access.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Gold OA</b>: Articles are freely available immediately upon publication, often with an article processing charge (APC).</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Hybrid OA</b>: Pay-to-open individual articles in subscription journals.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Green OA</b>: Self-archiving of postprints, after an embargo period.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="5" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Benefits</b>: Removing the paywall barrier, increasing visibility, and global accessibility.</div>
  </li>
</ul>

<img src="./assets/OA.png" class="absolute top-1/2 left-5/6 -translate-x-1/2 -translate-y-1/2 w-3/7 rounded-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 📄 Open Papers

🚩 Preregistration & Registered Reports

<ul class="text-5 w-170" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Preregistration</b>: Registering study plans and hypotheses before data collection begins.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Registered Reports</b>: Peer review of study plans before data collection, with in-principle acceptance.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Use cases</b>: Planned systemaic reviews, hypothesis-driven confirmatory studies, and clinical trials.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Benefits</b>: Peer-review before data collection, and commitment to publish regardless of results.</div>
  </li>
</ul>

<img src="./assets/prereg.png" class="absolute top-1/2 left-5/6 -translate-x-1/2 -translate-y-1/2 w-2/9 rounded-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 📄 Open Papers

👀 Other practical considerations

<ul class="text-5 w-full" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>COBIDAS guidelines</b>: Developed by OHBM's Committee on Best Practices in Data Analysis and Sharing.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>A set of community-endorsed guidelines for how to conduct, document, and report neuroimaging studies.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Neuroimaging pipelines are complex; hence, small undocumented detail can impact reproducibility.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>The <a href="https://www.humanbrainmapping.org/files/2016/COBIDASreport.pdf" target="_blank" rel="noopener noreferrer">COBIDAS report</a> provides detailed recommendations for reporting different steps of a neuroimaging study.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🗃️ Open Data

🤔 What does it mean for data to be open?

<ul class="text-5 w-full" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open Data ≠ “everything is public / unregulated”</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <ul class="ml-16">
      <li class="pb-2"><span class="font-semibold">Public</span>: Freely accessible to anyone without restrictions.</li>
      <li class="pb-2"><span class="font-semibold">Controlled Access</span>: Shared under agreements to protect sensitive information.</li>
      <li class="pb-2"><span class="font-semibold">Partially Open</span>: Only derivatives, summaries, or anonymized subsets shared.</li>
    </ul>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Sharing sensitive data requires privacy safeguards, ethical approval, and de-identification.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="4" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Should follow <a href="https://ardc.edu.au/resource-hub/making-data-fair/" target="_blank" rel="noopener noreferrer">FAIR principles</a>: <b>Findable</b>, <b>Accessible</b>, <b>Interoperable</b>, & <b>Reusable</b>.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 🗃️ Open Data

💡 Practical tips for sharing neuroimaging data

<ul class="text-5 w-full" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Consent</b>: Plan ahead to share data you collect (check out <a href="https://open-brain-consent.readthedocs.io/en/latest/" target="_blank" rel="noopener noreferrer">Open Brain Consent template</a>).</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Data Organization</b>: Follow the  <a href="https://bids.neuroimaging.io/" target="_blank" rel="noopener noreferrer">BIDS standard</a> in sharing data and metadata.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Publishing data</b>: Either using field-specific repositories (e.g. <a href="https://openneuro.org/" target="_blank" rel="noopener noreferrer">OpenNeuro</a>, <a href="https://neurovault.org/" target="_blank" rel="noopener noreferrer">NeuroVault</a>, <a href="https://balsa.wustl.edu/" target="_blank" rel="noopener noreferrer">BALSA</a> & <a href="https://www.dandiarchive.org/" target="_blank" rel="noopener noreferrer">DANDI</a>) or general-purpose platforms (e.g. <a href="https://osf.io/" target="_blank" rel="noopener noreferrer">OSF</a>, <a href="https://figshare.com/" target="_blank" rel="noopener noreferrer">figshare</a>, <a href="https://datadryad.org/" target="_blank" rel="noopener noreferrer">dryad</a>, & <a href="https://zenodo.org/" target="_blank" rel="noopener noreferrer">Zenodo</a>).</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Minimal data sharing</b>: Share essential derivatives (e.g. via GitHub) with clear documentation to support reproducibility and usability.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="5" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>If sharing data, make sure to link it to your manuscript/preprint and shared code.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

⚡ Terminology

<ul class="text-5 w-full" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Open Source Software</b>: Software with source code that anyone can inspect, modify, and enhance.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Open Research Notebooks</b>: Code snippets and documentation that describe research processes and analyses.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open code sharing aims to facilitate reproducibility of findings, while enabling future research and collaboration.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="4" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Next, we will review best practices that facilitate open code sharing for a research project.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🐘 in the room!

<img src="./assets/elephant.webp" v-click="[1,5]" class="absolute top-1/2 left-2/3 -translate-x-1/2 -translate-y-1/2 w-1/2 rounded-lg shadow-lg">

<ul class="text-4 w-2/5" v-click="[1,5]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Many of us hesitate to share code, often out of fear of being judged.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>There are <b>simple, effective</b> ways to boost code quality.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>These require little time, and can save us significant effort down the line.</div>
  </li>
</ul>

<ul class="absolute text-4 w-4/5 top-1/3 left-1/10 w-4/5" v-click="5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="[5,6]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Code sharing is no longer a luxury, it’s increasingly expected, made easier by accessible tools and community-driven standards.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="6">
    <div class="text-cyan-500" v-click="[6,7]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Open science is gaining momentum, and with it, a welcome shift: <b>code doesn’t need to be flawless to be valuable</b>.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="7">
    <div class="text-cyan-500" v-click="7" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Any effort to share code is generally appreciated far more than not sharing anything at all.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Commenting</b> 💭</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Comments are essential for making code shareable and understandable.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Where do I place comments?</b></div>
  </li>
</ul>

<div class="absolute text-4 w-3/5 left-1/5 top-4/8" v-click="[5,6]" v-motion :initial="{ x: -50}" :enter="{ x : 0}" :leave="{ x : 50}">
  <b>Top-level script comments:</b> For each script, include a brief description of its purpose, inputs, and outputs. Include at least one example of how to run the script.
</div>

<div class="absolute text-4 w-3/5 left-1/5 top-4/8" v-click="6" v-motion :initial="{ x: -50}" :enter="{ x : 0}" :leave="{ x : 50}">
  <b>Inline comments:</b> Throughout your code, include comments explaining what key blocks or lines are doing.
</div>

<div class="absolute text-4 w-3/5 left-1/5 top-5/8" v-click="7">
  This isn’t just for others, it’ll help your future self, too! 😅
</div>

<img src="./assets/code_comments.jpg" v-click="[2,4]" class="absolute top-3/5 left-2/3 -translate-x-1/2 -translate-y-1/2 w-2/5 rounded-lg shadow-lg">


<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Variables</b> ☢️</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="[2,4]">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Avoid hard-coding values.</b> Instead of embedding parameters directly into your code (e.g., file paths, thresholds, or flags), assign them to variables.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="[3,4]">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Centralize configurable parameters.</b> Define variables that others might need to modify, such as input/output paths or settings, at the top of your script.</div>
  </li>
</ul>

<img src="./assets/variable.png" v-click="4" class="absolute top-3/5 left-1/2 -translate-x-1/2 -translate-y-1/2 w-3/5">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Functions</b> 🪄</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Functions</b> are reusable building blocks. Break your code into logical, modular, reusable functions wherever possible.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>A good rule of thumb:</b> If a code block appears more than twice, it's probably worth turning into a function.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5 w-3/4" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Eliminate Duplication</b> 🗑️</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Within your own code:</b> Use functions to avoid copy-pasting.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Beyond your code:</b> Don’t reinvent the wheel! Most languages offer high-quality libraries for common tasks.</div>
  </li>
</ul>

<img src="./assets/library_functions.png" v-click="4" class="absolute top-5/8 left-5/6 -translate-x-1/2 -translate-y-1/2 w-2/7 rounded-lg shadow-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5 w-3/4" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Naming Matters</b> 💬</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Use meaningful names:</b> Choose descriptive names for variables and functions. The broader their scope or importance, the more informative the name should be.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Tab Completion:</b> Most modern text editors support tab completion, so long, descriptive names don’t slow you down!</div>
  </li>
</ul>

<img src="./assets/variable_name.webp" v-click="2" class="absolute top-75 left-5/6 -translate-x-1/2 -translate-y-1/2 w-1/4">

<div class="absolute top-91 left-22 h-29 w-140 overflow-hidden rounded-lg">
  <img src="./assets/tab_completion.webp" v-click="3" class="w-150 max-w-none" style="object-fit: cover; object-position: 0px -50px;">
</div>


<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Dependencies</b> 📦</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>List script requirements:</b> Include a <code>requirements.txt</code> file (or equivalent) to specify the dependencies needed to run your code.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Alternatively, create a <b>Getting Started</b> section to your project's <code>README</code> file with clear setup instructions.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5 w-3/4" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Avoid Commenting Out Code</b> ⚠️</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Don’t</b> toggle code behavior by commenting and uncommenting blocks.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Instead, use <code>if/else</code> statements, configuration files, or flags for control flow.</div>
  </li>
</ul>

<img src="./assets/bad_comments.jpeg" v-click="2" class="absolute top-1/2 left-5/6 -translate-x-1/2 -translate-y-1/2 w-1/4 rounded-lg shadow-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

👣 Small Steps Toward Better Coding Practices!

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Archive Your Code</b> 🗂️</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>To make your code citable and discoverable, consider archiving it on a DOI-issuing repository.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Zenodo</b> integrates seamlessly with GitHub, allowing you to create a citable snapshot of your project.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🌵 Version Control with Git and GitHub

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Why Version Control?</b> 🤔</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>To track changes to your scripts over time.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Safe experimentation with branches.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Easy collaboration.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="5" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Keep full history of your decisions.</div>
  </li>
</ul>

<img src="./assets/vc.jpg" v-click="[2,3]" class="absolute top-1/2 left-4/5 -translate-x-1/2 -translate-y-1/2 w-1/4 rounded-lg">
<img src="./assets/branch.png" v-click="[3,4]" class="absolute top-1/2 left-8/11 -translate-x-1/2 -translate-y-1/2 w-3/7 rounded-lg">
<img src="./assets/git-branches.png" v-click="[4,5]" class="absolute top-1/2 left-8/11 -translate-x-1/2 -translate-y-1/2 w-3/7 rounded-lg">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🌵 Version Control with Git and GitHub

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Why GitHub?</b> 🤔</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Public (and/or private) repository hosting</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Issues, pull requests → structured collaboration</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Easy to link with Zenodo → create citable DOIs</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="5" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Free web hosting for your research (GitHub Pages).</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🌵 Version Control with Git and GitHub

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Looking for a tutorial?</b> Check out <a href="https://mri.sbollmann.net/index.php/2020/06/14/introduction-to-git-and-github-for-ohbm-brainhack-traintrack-2020/" target="_blank" rel="noopener noreferrer">Steffen Bollmann's Video Tutorial</a>.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Best Practices:</b></div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Commit early, commit often</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Use clear commit messages</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="5" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Include README + environment file + example usage.</div>
  </li>
</ul>

<img src="./assets/message.webp" v-click="[4,5]" class="absolute top-3/5 left-8/11 -translate-x-1/2 -translate-y-1/2 w-2/7 rounded-lg">


<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🚀 Jupyter Notebooks to the Rescue

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Not every research project results in a software package release.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>In these cases preparing a software repository is an overkill and a barrier to code sharing</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Next, we will discuss how Jupyter Notebooks provide a better solution for fast dissemination of research code.</div>
  </li>
</ul>

<img src="./assets/jupyter-logo.png" v-click="3" class="absolute top-65 left-2/5 w-1/5" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🚀 Jupyter Notebooks to the Rescue

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Idea:</b> Gradual code writing in a Jupyter Notebook, synced over GitHub, enables seamless provision of open code once a project is final.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div>Basically, backup every analysis on Git from the get-go. If you take the best practices discussed earlier, you can release the repository openly once the project is finalized.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Note</b>: Whatever programming language you use, there's a good chance it already has a Jupyter integration.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="4" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Advantage</b>: Online rendering on GitHub + Live execution support (via Binder or Colab).</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🚀 Jupyter Notebooks to the Rescue

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2">
    <div class="text-cyan-500" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Recommended directory structure:</b></div>
  </li>
</ul>


```bash
──▶ project_directory/              # To be tracked by git
    ├── notebooks/                  # All Jupyter notebooks (.ipynb files)
    │   ├── step_1/                 # Divide your analysis into different steps
    │   │   └── analysis_1.ipynb
    │   ├── step_2/
    │   │   └── analysis_2.ipynb
    ┆   ┆
    │   └── README.md               # Overview or instructions for notebooks
    ├── data/                       # Raw/processed data files
    ├── scripts/                    # [OPTIONAL] Standalone scripts and utility functions
    ├── docs/                       # [OPTIONAL] Documentation
    ├── environment.yml             # or requirements.txt (for dependencies)
    └── README.md                   # Project overview and instructions
```



<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility

🚀 Jupyter Notebooks to the Rescue

Points to Consider:

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Notebook Narrative:</b> Keep your notebooks readable by using markdown cells to explain your analysis steps.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Avoid Large Outputs:</b> To keep notebooks lightweight and fast to load, avoid embedding very large files or images.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ x: -50, color: '#FFF' }" :enter="{ x: 0, color: '#3BC' }" :leave="{ x: -50, color: '#FFF' }"><carbon:send /></div>
    <div><b>Use Git LFS:</b> If your notebooks or data files are large, consider using <a href="https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage">Git Large File Storage</a>.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility: Visualizations

👀 Why Visualizations Matter

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="[1,2]">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>In scientific research, figures often outlast the text. They are what readers remember and what journalists spotlight.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="[5,6]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>This figure became <b>the public face of the study</b>, an iconic example of how visualizations can amplify a paper’s reach and cultural footprint. Yet despite its popularity, <ins>the original image remains difficult to reproduce</ins>, as standards for sharing visualization scripts were not commonplace in 2014.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="6">
    <div class="text-cyan-500" v-click="6" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>Fortunately, the field has evolved. Visualization science now emphasizes openness and reproducibility, supported by a growing ecosystem of tools.</div>
  </li>
</ul>

<div  v-click="[2,5]" class="absolute top-35 left-1/6 w-10/15" v-motion :initial="{ x: -50}" :enter="{ x : 0}" :leave="{ x : 50}">
  <img src="./assets/petri.jpg">
  <div class="relative left-150 top--8 text-teal-500"><a href="https://doi.org/10.1098/rsif.2014.0873">Petri et al. (2014)</a></div>
</div>

<img src="./assets/ted-1.png" v-click="[3,5]" class="absolute top-32 left-1/9 w-1/6 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/ted-3.png" v-click="[3,5]" class="absolute top-60 left-1/8 w-1/7 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/ted-2.png" v-click="[3,5]" class="absolute top-50 left-1/14 w-1/8 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/ted-4.png" v-click="[3,5]" class="absolute top-90 left-1/16 w-1/5 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<img src="./assets/med-1.png" v-click="[4,5]" class="absolute top-25 left-9/16 w-1/4 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/med-2.png" v-click="[4,5]" class="absolute top-40 left-12/16 w-1/5 opacity-95 border-2 border-teal-600 rounded-lg shadow-lg" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility: Visualizations

🖥️ Code- vs. GUI-Based Visualizations

<ul class="text-5 w-3/4" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>Two common ways of creating scientific visualizations:</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>GUI-based visualizations</b></div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="3" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Code-based visualizations</b></div>
  </li>
</ul>

<img src="./assets/gui-vis.webp" v-click="[2,3]" class="absolute top-2/6 left-3/7 w-1/2 rounded-lg shadow-lg" v-motion :initial="{ x: -50 }" :enter="{ x: 0 }" :leave="{ x: 50 }">
<img src="./assets/code-vis.png" v-click="3" class="absolute top-4/13 left-3/6 -translate-x-1/2 -translate-y-1/2 w-1/3 rounded shadow-lg" v-motion :initial="{ x: -50 }" :enter="{ x: 0 }" :leave="{ x: 50 }">

<myFooter />

---
layout: default
transition: slow-fade
---

# 💻 Open Code and Reproducibility: Visualizations

✳️ Why Use Programmatic Visualizations?

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Reproducibility:</b> Code-based visualizations are inherently more reproducible.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Flexibility:</b> Seamlessly tweak styles, input data, or visualization parameters.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Scalability:</b> Make many visualizations at once, e.g., for animations or sensitivity analyses.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Interactivity:</b> Support interactive plots, embedded in notebooks and web applications.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="[5,6]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Automation:</b> Integrate visualizations into your analysis pipelines, no manual exports.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="6">
    <div class="text-cyan-500" v-click="[6,7]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Skill reusability:</b> The steep learning curve is offset by code reusability across projects.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="7">
    <div class="text-cyan-500" v-click="7" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Find out more:</b> <a href="https://sina-mansour.github.io/ohbm2025-reproducible-research/intro.html" target="_blank">This Jupyter Book on Reproducible visualizations.</a></div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# ✨ Concluding Remarks

⚖️ Open Science: Balancing Challenges & Opportunities

<ul class="text-5" v-click="1" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <li class="flex gap-2 pb-2" v-click="1">
    <div class="text-cyan-500" v-click="[1,2]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>Incentive structures still favor publication quantity.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="2">
    <div class="text-cyan-500" v-click="[2,3]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>Promoting and upkeep of open science practices requires extra time and effort.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="3">
    <div class="text-cyan-500" v-click="[3,4]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div><b>Small steps:</b> Today we discussed several small, practical steps to integrate open science practices in our research routines.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="4">
    <div class="text-cyan-500" v-click="[4,5]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>Challenges aside, open science practices can also be rewarding, from increased visibility to new collaborations.</div>
  </li>
  <li class="flex gap-2 pb-2" v-click="5">
    <div class="text-cyan-500" v-click="[5,6]" v-motion :initial="{ rotate: -200 }" :enter="{ rotate: 0 }" :leave="{ rotate: 200 }"><carbon:send /></div>
    <div>The tides are slowly turning; early-career researchers who embrace open science are ahead of the curve, less burdened by it.</div>
  </li>
</ul>

<myFooter />

---
layout: default
transition: slow-fade
---

# 📖 Acknowledgements

<img src="./assets/NUS-logo.png" v-click="[1,2]" class="absolute top-40 left-20 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/csc-logo.png" v-click="[1,2]" class="absolute top-65 left-20 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/cbig-logo.jpg" v-click="[1,2]" class="absolute top-90 left-20 h-1/6 pt-2 pb-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<div class="absolute top-95 left-45 w-30 text-primary font-bold font-size-3" v-click="[1,2]" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">Computational Brain Imaging Group</div>

<img src="./assets/unimelb-logo.png" v-click="[1,2]" class="absolute top-40 left-80 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/MMS-logo.jpg" v-click="[1,2]" class="absolute top-65 left-95 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/sys-logo.png" v-click="[1,2]" class="absolute top-90 left-87 h-1/6 p-4" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<img src="./assets/ohbm-logo.png" v-click="[1,2]" class="absolute top-40 left-155 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/ossig-logo.svg" v-click="[1,2]" class="absolute top-65 left-160 h-1/6 p-2" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/neuro-logo.png" v-click="[1,2]" class="absolute top-94 left-155 h-1/9 p-4" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">
<img src="./assets/os-prizes.png" v-click="[1,2]" class="absolute top-90 left-190 h-1/6 p-4" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<img src="./assets/thanks.png" v-click="[2,3]" class="absolute top-30 left-80 h-2/3" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">

<img src="./assets/Questions.png" v-click="3" class="absolute top-30 left-80 h-2/3" v-motion :initial="{ rotate: -200, scale: 0.1, transition: { duration: 300 } }" :enter="{ rotate: 0, scale: 1, transition: { duration: 300 } }" :leave="{ rotate: 200, scale: 0.1, transition: { duration: 300 } }">


<myFooter />
