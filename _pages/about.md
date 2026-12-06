---
layout: about
title: Home
permalink: /
subtitle: <a href='#'>Mathematics Olympiad, IOQM, RMO, INMOTC, INMO, IMOTC, Notes, Handouts, Problems, Solutions, Training Programs, Problem Solving Sessions, pdf</a>.

# profile:
#   align: right
#   image: MOPSS.jpg
#   image_circular: false # crops the image to make it circular
#   more_info: >

news: true # includes a list of news items

selected_papers: false # true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # true # includes a list of news items
  scrollable: false # true # adds a vertical scroll bar if there are more than 3 news items
  limit: # 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts

tabs: true
giscus_comments: true
pretty_table: true
mermaid:
  enabled: true
  zoomable: true
---

<div class="motp-home">

  <section class="motp-home-section">
    <div class="motp-section-heading">
      <span class="motp-section-kicker">GET STARTED</span>
      <h2>Explore</h2>
      <p>
        Find problems, notes and information about mathematical
        olympiads.
      </p>
    </div>

    <div class="motp-feature-grid">

      <a href="{{ '/eligibility/' | relative_url }}"
         class="motp-feature-card motp-feature-blue">
        <span class="motp-feature-icon">
          <i class="fas fa-graduation-cap"></i>
        </span>
        <span class="motp-feature-content">
          <strong>Olympiad Programme</strong>
          <span>
            Information about IOQM, RMO, INMO and the subsequent
            stages of the Indian Mathematical Olympiad Programme.
          </span>
          <span class="motp-card-link">Explore the programme <i class="fas fa-arrow-right"></i></span>
        </span>
      </a>

      <a href="{{ '/pastpapers/' | relative_url }}"
         class="motp-feature-card motp-feature-teal">
        <span class="motp-feature-icon">
          <i class="fas fa-file-pdf"></i>
        </span>
        <span class="motp-feature-content">
          <strong>Problem Library</strong>
          <span>
            Explore past question papers and collections of mathematical
            olympiad problems.
          </span>
          <span class="motp-card-link">Browse problems <i class="fas fa-arrow-right"></i></span>
        </span>
      </a>

      <a href="{{ '/notes/' | relative_url }}"
         class="motp-feature-card motp-feature-orange">
        <span class="motp-feature-icon">
          <i class="fas fa-book-open"></i>
        </span>
        <span class="motp-feature-content">
          <strong>Lecture Notes</strong>
          <span>
            Explore mathematical ideas and techniques through 
            topic-wise notes on some key areas of olympiad mathematics.
          </span>
          <span class="motp-card-link">Explore lecture notes <i class="fas fa-arrow-right"></i></span>
        </span>
      </a>

      <a href="{{ '/resources/' | relative_url }}"
         class="motp-feature-card motp-feature-purple">
        <span class="motp-feature-icon">
          <i class="fas fa-book-reader"></i>
        </span>
        <span class="motp-feature-content">
          <strong>Training and Resources</strong>
          <span>
            Browse books, useful websites, training programmes 
            and other resources that may be helpful in exploring 
            mathematical problem solving.
          </span>
          <span class="motp-card-link">Browse resources <i class="fas fa-arrow-right"></i></span>
        </span>
      </a>

    </div>
  </section>

  <section class="motp-programme-section">
    <div class="motp-programme-icon">
      <i class="fas fa-award"></i>
    </div>

    <div class="motp-programme-content">
      <!-- <span class="motp-section-kicker">INDIA</span> -->
      <h2>Indian Mathematical Olympiad Programme</h2>

      <p class="motp-programme-intro">
        The 
        {% assign key = "molink_" | append: site.data.lnk.moyr | remove: "20" | remove: "--" %}
        <a class="motp-text-link" href="{{ site.data.lnk[key] }}">Indian Mathematical Olympiad Programme</a>,
        organized by the
        <a class="motp-text-link" href="{{ site.data.lnk.hbcselink }}">Homi Bhabha Centre for Science Education (HBCSE)</a>,
        consists of several stages through which students are selected
        to represent India at the following international mathematical
        olympiads: 
        the
        <a class="motp-international-link stage-blue"
          href="https://www.imo-official.org">International Mathematical Olympiad (IMO)</a>,
        the
        <a class="motp-international-link stage-teal"
          href="https://www.egmo.org">European Girls' Mathematical Olympiad (EGMO)</a>,
        and the
        <a class="motp-international-link stage-orange"
          href="https://www.apmo-official.org">Asian Pacific Mathematics Olympiad (APMO)</a>.
        <!-- <a class="motp-international-link stage-blue"
          href="https://www.imo-official.org">IMO</a>
        &nbsp;·&nbsp;
        <a class="motp-international-link stage-teal"
          href="https://www.egmo.org">EGMO</a>
        &nbsp;·&nbsp;
        <a class="motp-international-link stage-orange"
          href="https://www.apmo-official.org">APMO</a>. -->
      </p>

      <div class="motp-stage-list-nouvelle">

        <a href="{{ '/ioqm/' | relative_url }}" class="stage-blue">
          <strong>IOQM</strong>
          Indian Olympiad Qualifier in Mathematics
        </a>

        <a href="{{ '/rmo/' | relative_url }}" class="stage-teal">
          <strong>RMO</strong>
          Regional Mathematical Olympiad
        </a>

        <a href="{{ '/inmotc/' | relative_url }}" class="stage-orange">
          <strong>INMOTC</strong>
          INMO Training Camp
        </a>

        <a href="{{ '/inmo/' | relative_url }}" class="stage-purple">
          <strong>INMO</strong>
          Indian National Mathematical Olympiad
        </a>

        <a href="{{ '/imotc/' | relative_url }}" class="stage-blue">
          <strong>IMOTC</strong>
          IMO Training Camp
        </a>

        <!-- <a href="{{ '/egmotc/' | relative_url }}" class="stage-teal">
          <strong>EGMOTC</strong>
          EGMO Training Camp
        </a> -->

        <a href="{{ '/eligibility/' | relative_url }}" class="stage-orange">
          <strong>Further stages</strong>
          Training and selection
        </a>
      </div>    

      <a class="motp-text-link" href="{{ '/eligibility/' | relative_url }}">
        Learn more about the programme <i class="fas fa-arrow-right"></i>
      </a>
    </div>
  </section>

  <section class="motp-programme-section">

    <div class="motp-programme-icon">
      <i class="fas fa-globe"></i>
    </div>

    <div class="motp-programme-content">

      <!-- <span class="motp-section-kicker">BEYOND INDIA</span> -->
      <h2>International Mathematical Olympiads</h2>

      <p>
        Explore other major international mathematical competitions,
        olympiads and problem-solving challenges.
      </p>

      <div class="motp-international-grid">

        <a href="{{ '/imo/' | relative_url }}" class="stage-blue">
          <strong>IMO</strong>
          International Mathematical Olympiad
        </a>

        <a href="{{ '/egmo/' | relative_url }}" class="stage-teal">
          <strong>EGMO</strong>
          European Girls' Mathematical Olympiad
        </a>

        <a href="{{ '/apmo/' | relative_url }}" class="stage-orange">
          <strong>APMO</strong>
          Asian Pacific Mathematics Olympiad
        </a>

        <a href="{{ '/moreolympiads/' | relative_url }}" class="stage-purple">
          <strong>Sharygin Geometry Olympiad</strong>
          International geometry competition
        </a>

        <a href="{{ '/moreolympiads/' | relative_url }}" class="stage-blue">
          <strong>Iranian Geometry Olympiad</strong>
          International geometry competition
        </a>

        <a href="{{ '/moreolympiads/' | relative_url }}" class="stage-teal">
          <strong>Tournament of Towns</strong>
          International mathematical competition
        </a>

      </div>

      <a class="motp-text-link" href="{{ '/moreolympiads/' | relative_url }}">
        Explore more mathematical olympiads
        <i class="fas fa-arrow-right"></i>
      </a>

    </div>

  </section>

</div>

{% capture lnmo %}{% include mdcode/lnmoall.md %}{% endcapture %}
{{ lnmo | markdownify }}

---

{% capture intro %}{% include md/intro.md %}{% endcapture %}
{{ intro | markdownify }}

## Why math olympiads are a valuable experience for high schoolers

{% details Click here to know more %}

- The post by Evan Chen on [Lessons from math olympiads](https://blog.evanchen.cc/2018/01/05/lessons-from-math-olympiads/) is worth reading.
- In a previous post, titled [Against the “Research vs. Olympiads” Mantra](https://blog.evanchen.cc/2016/08/13/against-the-research-vs-olympiads-mantra/), Evan Chen discussed why math olympiads should not be judged by their relevance to research mathematics. He mentions that in that post, he failed to actually explain why he thinks math olympiads are a valuable experience for high schoolers. In the post [Lessons from math olympiads](https://blog.evanchen.cc/2018/01/05/lessons-from-math-olympiads/), he puts the amends.
- and the last, but not the least, could be to take a look at the following [vision](https://imof.co/) of the [IMO Foundation](https://imof.co/), which is a charity supporting the International Mathematical Olympiad ([IMO](https://www.imo-official.org/)).

> It is the aim of the IMO to bring young people together from all over the world to enjoy the challenges of mathematics in a spirit of friendly competition. This provides a stimulus for Mathematics in each of the participating countries as young people strive for selection. Whist clearly it is a competitive event, for most participants, it is the people that they meet and the shared joy of discovery that is what they regard as most worthwhile. It is common that lifelong friendships are forged at IMO events.
> {% enddetails %}

---

## [Geoff Smith](<https://en.wikipedia.org/wiki/Geoff_Smith_(mathematician)>)

is a British mathematician. He has been the [leader of the UK IMO team](https://www.imo-official.org/results/team/country/UNK/) during 2002--2010, 2013--2018, 2022. He [has been awarded](https://www.imo-register.org.uk/golden-microphone.html) the IMO Golden Microphone thrice (during 2006, 2009, 2014).

{% details Click here to know more %}

{% capture geoff_smith %}{% include md/geoffsmith.md %}{% endcapture %}
{{ geoff_smith | markdownify }}

{% enddetails %}

---

## Goal of <a href="{{ site.url }}{{ site.baseurl }}/">this website</a> (aka Why another website? What is its use?!)

{% details Click here to know %}

- To provide a brief introduction to Mathematical Olympiad.
- To serve as a website for the [MOPSS]({{ site.url }}{{ site.baseurl }}/MOPSS/) program at IISER Bhopal, to be held in person, from August 2024 to November 2024.
  - We have plans to post notes containing the details of those sessions.
- To provide handouts on the topics of [Algebra]({{ site.url }}{{ site.baseurl }}/alg/), [Combinatorics]({{ site.url }}{{ site.baseurl }}/comb/), [Geometry]({{ site.url }}{{ site.baseurl }}/geo/), and [Number Theory]({{ site.url }}{{ site.baseurl }}/nt/), and to have them arranged across different sub-topics.
  - These notes may be helpful to the students who would like to have a look at some of the past RMO problems, in order to have an idea of the notions/topics involved, and/or to have a glimpse before getting started, or just curious about it.
  - These notes may also be helpful to the students, who would like to prepare and would like to have the relevant questions organized across the topics and sub-topics.
    {% enddetails %}

---

## I am enthusiastic about math/math olympiads and/or teaching math to high schoolers. How may I contribute?

{% details Click here to know %}

- One may reach to schools, to high schoolers.
- One may explain about Olympiads, and spread awareness about it.
- One may encourage people (for instance, students, teachers or anyone enthusiastic/curious about math olympiad) to go through this website (and suggest a careful reading of the homepage!).
- Next, a student interested in math olympiad, may browse through the handouts posted here (this will grow with time).
- A person with passion in teaching high school students could use the handouts as a problem bag, or in other way.
- What else? For instance, if one has interest in a science subject(s) other than (or parallel to) mathematics, then one may refer to the [webpage of HBCSE](https://olympiads.hbcse.tifr.res.in/), which has information about olympiads ([past papers](https://olympiads.hbcse.tifr.res.in/how-to-prepare/past-papers/)) on the following subjects, and may repeat the same process as above adapted to those subjects!
  - Astronomy
  - Biology
  - Chemistry
  - Junior Science
  - Physics
    {% enddetails %}

---
