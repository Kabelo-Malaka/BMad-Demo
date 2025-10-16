# Brainstorming Session Results

**Session Date:** 2025-10-02
**Facilitator:** Business Analyst Mary 📊
**Participant:** User

---

## Executive Summary

**Topic:** Snake Game Web App with Score & Progress Persistence

**Session Goals:** Create a web-based snake game that saves past scores and progress, with focus on user engagement and cross-device functionality

**Techniques Used:**
- Role Playing (User Perspectives)
- Morphological Analysis (Feature Matrix)

**Total Ideas Generated:** 25+ feature components across 5 categories

### Key Themes Identified:
- **Cross-device persistence** - Critical for casual players who don't want to lose progress
- **Social competition** - Global and friends leaderboards to engage competitive players
- **Achievement systems** - Badges and challenges for long-term engagement
- **Visual feedback** - Immediate gratification and improvement tracking
- **Modern web experience** - Clean, responsive design for broad accessibility

---

## Technique Sessions

### Role Playing - User Perspectives (20 min)

**Description:** Explored the snake game from different user perspectives to identify key requirements and user needs.

**User Personas Explored:**

1. **The Casual Player**
   - Motivation: Track their scores over time
   - Needs: Visual feedback when they improve, post-game score display
   - Key frustration: Losing scores when switching devices
   - Requirement: Cross-device score persistence

2. **The Competitive Player**
   - Motivation: Beat high scores, track improvements, compete with others
   - Needs: Global leaderboards, friends-only leaderboards, achievements/badges for milestones
   - Engagement drivers: New challenges, earning badges for achievements
   - Requirement: Rich competitive features and progression systems

**Insights Discovered:**
- Different user types have complementary (not conflicting) needs
- Persistence features serve both casual tracking and competitive comparison
- Social features are key differentiator from classic snake games
- Cross-device sync is non-negotiable for modern web apps

**Notable Connections:**
- Achievement badges satisfy both casual players (visual feedback) and competitive players (status/bragging rights)
- Score history serves casual players (personal improvement) and competitive players (trend analysis)
- Modern look appeals to broad audience without alienating any persona

---

### Morphological Analysis - Feature Matrix (15 min)

**Description:** Systematically broke down the game into parameters and identified all feature options for comprehensive PRD planning.

**Complete Feature Matrix:**

#### 1. Game Mechanics
- Classic snake movement (arrow keys/WASD controls)
- Speed increases as snake grows
- Collision detection (walls and self-collision)
- Food/pellet spawning system
- Grid-based movement

#### 2. Persistence Features
- Score saving after each game
- High score tracking
- Cross-device sync (cloud-based)
- Game history/past scores storage
- Auto-save functionality

#### 3. Social Features
- Global leaderboard
- Friends-only leaderboard
- Score sharing with friends
- Score comparison with other users

#### 4. Progression Systems
- Achievements/badges for milestones
- New challenges (ongoing content updates)
- Visual feedback on improvement
- Post-game score display with improvement indicators

#### 5. UI/Visual Style
- Modern look and feel
- Smooth animations
- Responsive web design

**Insights Discovered:**
- 5 distinct feature categories create clear PRD structure
- All features align with identified user needs
- Feature set is comprehensive but focused on core value proposition
- Technical architecture needs: user accounts, database, cloud sync, real-time leaderboards

---

## Idea Categorization

### Immediate Opportunities
*Ideas ready to implement now*

1. **Core Game Engine**
   - Description: Classic snake mechanics with modern web technologies
   - Why immediate: Foundation for all other features; well-understood implementation
   - Resources needed: HTML5 Canvas/WebGL, JavaScript game loop, basic collision detection

2. **Local Score Persistence**
   - Description: Save scores to browser localStorage as MVP before cloud sync
   - Why immediate: Provides immediate value; can be upgraded to cloud later
   - Resources needed: localStorage API, score data structure

3. **Modern UI Design**
   - Description: Clean, responsive interface with smooth animations
   - Why immediate: Sets quality bar and user expectations from day one
   - Resources needed: CSS3, responsive design framework, animation library

### Future Innovations
*Ideas requiring development/research*

1. **Cross-Device Cloud Sync**
   - Description: User accounts with cloud-based score synchronization
   - Development needed: Backend infrastructure, authentication system, database design
   - Timeline estimate: Phase 2 (after MVP launch)

2. **Global & Friends Leaderboards**
   - Description: Real-time competitive rankings with social connections
   - Development needed: Backend API, user relationship system, real-time updates
   - Timeline estimate: Phase 2-3 (requires user accounts first)

3. **Achievement & Badge System**
   - Description: Milestone-based rewards with visual progression tracking
   - Development needed: Achievement logic engine, badge design, notification system
   - Timeline estimate: Phase 3 (after core engagement established)

4. **Dynamic Challenge System**
   - Description: Rotating challenges and special game modes
   - Development needed: Challenge generation logic, game mode variations, content pipeline
   - Timeline estimate: Phase 4 (ongoing content strategy)

### Insights & Learnings
*Key realizations from the session*

- **Phased approach is essential**: Start with core mechanics + local persistence, then layer social/competitive features
- **User accounts are the gateway**: Most advanced features (sync, leaderboards, friends) require authentication infrastructure
- **Cross-device sync is MVP-critical**: Users identified this as a key frustration to avoid, should be prioritized
- **Social features drive retention**: Competitive players need leaderboards and challenges to stay engaged long-term
- **Modern design is table-stakes**: Visual quality and smooth UX expected for web apps in 2025

---

## Action Planning

### Top 3 Priority Ideas

#### #1 Priority: Core Snake Game + Local Persistence
- **Rationale:** Foundation for everything else; delivers immediate playable value
- **Next steps:**
  1. Set up web project structure (HTML/CSS/JS)
  2. Implement game mechanics (movement, collision, scoring)
  3. Add localStorage for score tracking
  4. Create post-game score display with improvement feedback
- **Resources needed:** Web development environment, game loop library (optional), testing framework
- **Timeline:** Sprint 1 (1-2 weeks)

#### #2 Priority: User Accounts + Cloud Sync
- **Rationale:** Solves critical pain point (losing scores on device switch); enables all future social features
- **Next steps:**
  1. Design authentication flow (email/social login)
  2. Set up backend infrastructure (Node.js/Python + database)
  3. Create user profile system
  4. Implement cloud score sync and migration from localStorage
- **Resources needed:** Backend framework, database (PostgreSQL/MongoDB), authentication service (Auth0/Firebase)
- **Timeline:** Sprint 2-3 (2-3 weeks)

#### #3 Priority: Leaderboards (Global + Friends)
- **Rationale:** Delivers on competitive player needs; creates viral sharing potential
- **Next steps:**
  1. Design leaderboard data structure and ranking algorithm
  2. Build global leaderboard API endpoints
  3. Implement friend connection system
  4. Create leaderboard UI with filtering (global/friends toggle)
- **Resources needed:** Real-time database updates, friend graph data model, efficient ranking queries
- **Timeline:** Sprint 4-5 (2-3 weeks)

---

## Reflection & Follow-up

### What Worked Well
- Role Playing technique quickly identified distinct user needs
- Morphological Analysis created clean feature breakdown perfect for PRD documentation
- User-driven approach (selecting techniques) kept focus on relevant outcomes
- Skipping SCAMPER saved time when it wasn't adding value

### Areas for Further Exploration
- **Monetization strategy**: How to sustain the game (ads, premium features, cosmetics)?
- **Technical architecture**: Specific tech stack decisions (framework, hosting, database)
- **Accessibility features**: Keyboard alternatives, screen reader support, color-blind modes
- **Analytics & metrics**: What user behavior data should we track for product improvements?

### Recommended Follow-up Techniques
- **First Principles Thinking**: For technical architecture decisions - break down to fundamentals
- **Assumption Reversal**: Challenge assumptions about snake game conventions - what could be different?
- **Resource Constraints**: "What's the absolute MVP if we had 2 weeks and $0 budget?" - clarify scope

### Questions That Emerged
- Should we support multiple game modes (classic, time attack, obstacles)?
- How do we handle cheating/score manipulation in leaderboards?
- What's the friend discovery mechanism (social login, invite codes, username search)?
- Do we need real-time multiplayer, or is async competition (leaderboards) sufficient?
- What achievement milestones are meaningful? (scores, games played, streaks?)

### Next Session Planning
- **Suggested topics:**
  1. Technical architecture deep-dive (tech stack, infrastructure, scalability)
  2. MVP scope definition and release planning
  3. Monetization and growth strategy
- **Recommended timeframe:** Within 1 week (before starting development)
- **Preparation needed:**
  - Research web game frameworks (Phaser.js, PixiJS, vanilla Canvas)
  - Evaluate backend options (Firebase vs. custom backend)
  - Review competitor snake games for inspiration and differentiation

---

*Session facilitated using the BMAD-METHOD™ brainstorming framework*
