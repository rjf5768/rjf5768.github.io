---
title: "Tenicue"
order: 1
redirect_from:
  - /portfolio/sportconnect-social-app/
excerpt: "AI Tennis Coaching & Player Discovery<br/><br/>Tenicue is an iOS app I designed and built on my own. Players record a short clip of their swing and get feedback on their technique, along with drills to practice. The app also helps them find nearby players at a similar level and message them to set up a time to hit. I built both the React Native app and its AWS backend.<br/><br/><span class='project-links'><a class='tc-btn tc-btn--dark' href='/files/tenicue/tenicue-marketing.mp4'><i class='fas fa-film'></i> Marketing Video</a><a class='tc-btn tc-btn--lime' href='/files/tenicue/tenicue-demo.mp4'><i class='fas fa-mobile-alt'></i> Live Phone Demo</a></span><br/><b>Built with:</b> React Native · TypeScript · Expo · AWS · OpenAI<br/><br/><img src='/images/555.jpg' style='width:23.5%; margin-right:1.5%;'><img src='/images/666.jpg' style='width:23.5%; margin-right:1.5%;'><img src='/images/777.jpg' style='width:23.5%; margin-right:1.5%;'><img src='/images/888.jpg' style='width:23.5%;'>"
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
