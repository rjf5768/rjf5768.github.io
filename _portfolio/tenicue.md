---
title: "Tenicue"
order: 1
redirect_from:
  - /portfolio/sportconnect-social-app/
excerpt: "An iOS app that turns short tennis clips into technique feedback and practice drills, and helps players find nearby partners at their level."
card:
  badge: APP
  meta: "Personal project · iOS"
  title: "Tenicue"
  image: /images/projects/tenicue-cover.jpg
  media: "2 videos"
  videos: true
  summary: "An iOS app that turns short tennis clips into technique feedback and practice drills, and helps players find nearby partners at their level. I designed and built the app and its AWS backend on my own."
  tags: [React Native, AWS, OpenAI]
collection: portfolio
---

<p class="project-tagline">AI Tennis Coaching &amp; Player Discovery</p>

I started Tenicue around two questions most recreational players have: what should I work on next, and who can I play with? The app answers the first with video-based coaching and the second with nearby player discovery and private messaging. I designed and built it on my own, from the mobile app to the backend.

<div class="project-videos">
  <figure class="project-video" id="marketing-video">
    <video controls playsinline preload="metadata" poster="/files/tenicue/tenicue-marketing-poster.jpg">
      <source src="/files/tenicue/tenicue-marketing.mp4" type="video/mp4">
    </video>
    <figcaption>
      <strong>Marketing Video</strong> · 0:45<br/>
      <a href="/files/tenicue/tenicue-marketing.mp4">Open full screen ↗</a>
    </figcaption>
  </figure>
  <figure class="project-video" id="live-demo">
    <video controls playsinline preload="metadata" poster="/files/tenicue/tenicue-demo-poster.jpg">
      <source src="/files/tenicue/tenicue-demo.mp4" type="video/mp4">
    </video>
    <figcaption>
      <strong>Live Phone Demo</strong> · 4:38<br/>
      <a href="/files/tenicue/tenicue-demo.mp4">Open full screen ↗</a>
    </figcaption>
  </figure>
</div>

## What I Built

- **AI coaching.** Players upload a short clip and get feedback on their technique, what to focus on next, and drills to practice. The analysis runs in the background, so nobody is stuck watching a loading screen.
- **Finding players and messaging.** Players can browse nearby players by skill level and distance, choose when to show up on the map, and chat in real time.
- **The whole app, on my own.** I designed and built both the iOS app and its cloud backend, from the first sketch to a working build on iPhone.

## What's Next

- **Multi-agent analysis.** I'm currently building a multi-agent version of the coach. Four agents each focus on one part of the stroke (stance, swing path, weight transfer, and contact point), and their findings are combined into one clear takeaway for the player.
- **A coach that improves itself.** I'm also working on a self-improving agent. The hard part is designing a good reward: one that favors feedback that is accurate and actually helps players get better, not feedback that just sounds convincing. I've been actively training against that reward so the analysis keeps getting sharper.

## Tech Stack

React Native · Expo · TypeScript · AWS Cognito · AppSync · DynamoDB · S3 · Lambda · Step Functions · OpenAI
