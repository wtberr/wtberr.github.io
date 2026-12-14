---
layout: page
title: "System-Optimal Traffic Routing via Reinforcement Learning"
description: "A centralized reinforcement-learning approach to congestion-aware traffic routing."
img: /assets/img/system-optimal-traffic-routing-poster.png
importance: 1
category: work
---

This project asks whether a centralized reinforcement-learning agent can improve traffic routing beyond individually optimal shortest-path choices. We train PPO on a congestion-aware grid calibrated with NYC taxi demand. Under uniform demand, the policy reached 88.4% of the best Dijkstra baseline reward with near-zero timeouts; realistic, spatially concentrated demand remains the more challenging setting.

[View the full poster]({{ '/assets/pdf/system-optimal-traffic-routing.pdf' | relative_url }})

<object
data="{{ '/assets/pdf/system-optimal-traffic-routing.pdf' | relative_url }}"
type="application/pdf"
width="100%"
height="1100"
aria-label="System-Optimal Traffic Routing via Reinforcement Learning poster"

>

  <p>
    Your browser cannot display the poster inline.
    <a href="{{ '/assets/pdf/system-optimal-traffic-routing.pdf' | relative_url }}">Open the full poster</a>.
  </p>
</object>
