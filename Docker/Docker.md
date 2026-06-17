- [ ] containers vs vms
- [ ] docker vs venv
- [ ] client - daemon - registry0
- [ ] copy on write
- [ ] Architecture
- [ ] Container
- [ ] Image 
- [ ] Docker Hub 
- [ ] Registry
- [ ] Commands
- [ ] Network , Port binding
- [ ] Volumes
- [ ] Docker File vs Docker compose
- [ ] Docker multi stage
- [ ] Docker automation
----------
Good timing, full-time conversion prep starting with Docker — let's make this count. Since you've already worked with Docker Compose, volumes, networking, and Dockerfiles in your Reddit clone, you're ahead of most candidates. Here's a structured roadmap:Here's how to think about each tier for your specific situation:
![[docker_interview_roadmap.png]]
**Tier 1 — Fundamentals** is pure theory but gets asked first in almost every interview. The key thing to know is _why_ containers are different from VMs — specifically that they share the host kernel and isolate using Linux **cgroups** (resource limits) and **namespaces** (process/network/filesystem isolation). Also understand the client-daemon-registry triangle.

**Tier 2 — Images & Dockerfiles** is where most practical questions come from. The layer caching system is a big one — interviewers love asking "why is your image large?" or "how would you optimize this Dockerfile?" Multi-stage builds are a must-know since you're doing microservices.

**Tier 3 — Networking & Storage** is high signal for microservices candidates specifically. Since your Reddit clone uses Docker Compose with multiple services, you should be able to explain how services find each other by name (Docker's embedded DNS), and when you'd use `bridge` vs `host` vs `overlay` networks.

**Tier 4 — Docker Compose** is your strongest area since you've built it. Go beyond "I used it" — be ready to explain `depends_on` with healthchecks (vs without), how environment-specific overrides work, and your own design decision of shared-host isolated-databases.

**Tier 5 — Production & Security** is what separates a full-time hire from an intern in interviews. Even knowing the basics — running as non-root, not baking secrets into images, using `--memory`/`--cpus` flags — puts you ahead. Connect it to your EPAM work where possible.

Want to start drilling any specific tier? Just tap a card or tell me which one and we'll go deep with mock questions + model answers.