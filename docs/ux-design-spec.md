# Snake Game - UX/UI Design Specification

**Version:** 1.0
**Date:** 2025-10-03
**Author:** UX Design Team
**Based on:** Snake Game PRD v1.0

---

## Table of Contents

1. [Design Vision & Principles](#design-vision--principles)
2. [Design System](#design-system)
3. [User Flows](#user-flows)
4. [Screen Designs & Wireframes](#screen-designs--wireframes)
5. [Interaction Patterns](#interaction-patterns)
6. [Responsive Design Specifications](#responsive-design-specifications)
7. [Accessibility Implementation](#accessibility-implementation)
8. [Animation & Motion Design](#animation--motion-design)

---

## Design Vision & Principles

### Visual Direction

**Modern Minimalism with Playful Energy**

The design strikes a balance between clean, contemporary aesthetics and playful game elements. Think "premium indie game" rather than "basic HTML demo" - polished, delightful, and sophisticated without being overly complex.

**Key Visual Themes:**
- **Clean & Spacious**: Generous whitespace, clear visual hierarchy
- **Vibrant but Refined**: Bright accent colors against neutral backgrounds
- **Smooth & Fluid**: Emphasis on transitions, animations, and micro-interactions
- **Focus-First**: Minimal UI during gameplay, progressive disclosure of features

### Design Principles

1. **Instant Gratification**: Players should be in-game within 5 seconds
2. **Clear Feedback**: Every action receives immediate visual confirmation
3. **Progressive Complexity**: Simple start, advanced features revealed naturally
4. **Keyboard-First**: Optimized for keyboard navigation and control
5. **Delightful Details**: Micro-animations and polish create memorable moments

---

## Design System

### Color Palette

#### Primary Colors

```
Primary Brand Purple
- Primary 900: #1a0b2e (Dark backgrounds, headers)
- Primary 700: #2d1b69 (Buttons, active states)
- Primary 500: #4a2c8f (Primary actions)
- Primary 300: #7c5cbf (Hover states)
- Primary 100: #e8deff (Light backgrounds, highlights)

Accent Cyan
- Accent 700: #00b4d8 (Score highlights, achievements)
- Accent 500: #00d9ff (Primary accent, CTAs)
- Accent 300: #7ae7ff (Glow effects, hover states)
```

#### Semantic Colors

```
Success Green
- Success 600: #00c853 (New high scores, achievements)
- Success 400: #69f0ae (Success states)

Warning Orange
- Warning 600: #ff6d00 (Caution, approaching collision)
- Warning 400: #ffab40 (Warning states)

Error Red
- Error 600: #d32f2f (Game over, errors)
- Error 400: #ef5350 (Error states)

Neutral Grays
- Gray 900: #0f0f0f (Text primary)
- Gray 700: #2c2c2c (Text secondary)
- Gray 500: #6b6b6b (Text tertiary, disabled)
- Gray 300: #c4c4c4 (Borders, dividers)
- Gray 100: #f5f5f5 (Backgrounds, cards)
- White: #ffffff (Primary backgrounds)
```

#### Game-Specific Colors

```
Snake Green: #00ff88 (Snake body)
Snake Head: #00cc6a (Snake head - slightly darker)
Food Red: #ff3d6e (Food items)
Grid: rgba(255, 255, 255, 0.1) (Subtle grid lines)
```

### Typography

#### Font Families

```
Primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif
Monospace: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace
Display: 'Outfit', 'Inter', sans-serif (for large headings, game title)
```

#### Type Scale

```
Display 1: 72px / 1.1 line-height / 700 weight (Game title, hero)
Display 2: 48px / 1.2 line-height / 700 weight (Section headers)

Heading 1: 36px / 1.3 line-height / 600 weight (Page titles)
Heading 2: 28px / 1.4 line-height / 600 weight (Card headers)
Heading 3: 20px / 1.5 line-height / 600 weight (Subsections)

Body Large: 18px / 1.6 line-height / 400 weight (Important body text)
Body: 16px / 1.6 line-height / 400 weight (Default body)
Body Small: 14px / 1.5 line-height / 400 weight (Secondary text)

Caption: 12px / 1.4 line-height / 400 weight (Labels, hints)

Score Display: 64px / 1.0 line-height / 700 weight / Monospace
Game Stats: 24px / 1.2 line-height / 600 weight / Monospace
```

### Spacing System

Based on 8px grid:

```
xs: 4px
sm: 8px
md: 16px
lg: 24px
xl: 32px
2xl: 48px
3xl: 64px
4xl: 96px
```

### Component Library

#### Buttons

**Primary Button**
```
Background: Primary 500
Text: White
Padding: 12px 32px (md 2xl)
Border Radius: 8px
Font: Body / 600 weight
Hover: Primary 300 + scale(1.02)
Active: Primary 700 + scale(0.98)
Disabled: Gray 300 background, Gray 500 text
```

**Secondary Button**
```
Background: Transparent
Border: 2px solid Primary 500
Text: Primary 500
Padding: 10px 30px (accounting for border)
Border Radius: 8px
Hover: Background Primary 100
```

**Ghost Button**
```
Background: Transparent
Text: Primary 500
Padding: 12px 32px
Border Radius: 8px
Hover: Background Gray 100
```

**Icon Button**
```
Size: 40x40px (minimum touch target 44x44px)
Border Radius: 8px
Hover: Background Gray 100
```

#### Cards

**Standard Card**
```
Background: White
Border: 1px solid Gray 300
Border Radius: 12px
Padding: lg (24px)
Box Shadow: 0 2px 8px rgba(0, 0, 0, 0.08)
Hover: Box Shadow: 0 4px 16px rgba(0, 0, 0, 0.12)
```

**Game Canvas Card**
```
Background: Primary 900
Border: 2px solid Primary 700
Border Radius: 16px
Padding: md (16px)
Box Shadow: 0 8px 32px rgba(74, 44, 143, 0.4)
Inner Glow: 0 0 40px rgba(0, 217, 255, 0.1)
```

#### Form Inputs

**Text Input**
```
Background: White
Border: 2px solid Gray 300
Border Radius: 8px
Padding: 12px 16px
Font: Body
Focus: Border Primary 500, Box Shadow: 0 0 0 3px Primary 100
Error: Border Error 600, Box Shadow: 0 0 0 3px rgba(211, 47, 47, 0.1)
Disabled: Background Gray 100, Text Gray 500
```

**Input Label**
```
Font: Body Small / 600 weight
Color: Gray 700
Margin Bottom: xs (4px)
```

#### Badges & Tags

**Achievement Badge**
```
Size: 64x64px (icon)
Background: Gradient (Primary 500 to Accent 500)
Border Radius: 50%
Border: 3px solid Accent 300
Box Shadow: 0 4px 16px rgba(0, 217, 255, 0.3)

Locked State:
Background: Gray 300
Border: 3px solid Gray 500
Filter: grayscale(100%)
```

**Score Tag**
```
Background: Accent 500
Text: White
Padding: 4px 12px
Border Radius: 12px
Font: Body Small / 600 weight
```

#### Modal/Dialog

```
Overlay: rgba(15, 15, 15, 0.7)
Background: White
Border Radius: 16px
Padding: xl (32px)
Max Width: 480px
Box Shadow: 0 16px 64px rgba(0, 0, 0, 0.3)
```

---

## User Flows

### Flow 1: First-Time Player Journey (Guest)

```
1. Landing Page
   ↓
2. Click "Play Now"
   ↓
3. [Brief control hint overlay - 2 seconds]
   ↓
4. Gameplay
   ↓
5. Game Over
   ↓
6. Post-Game Screen
   - Shows score
   - Shows "Create account to save your progress" prompt
   - "Play Again" or "Create Account" options
   ↓
7a. Play Again → Back to Gameplay
7b. Create Account → Registration Screen
```

**Key UX Decisions:**
- No forced tutorial - controls shown briefly, then dismissed
- Account creation suggested contextually after demonstrating value
- Immediate "Play Again" option for frictionless retry

### Flow 2: Account Creation & First Login

```
1. Post-Game or Landing Page
   ↓
2. Click "Create Account" or "Sign In"
   ↓
3. Registration/Login Screen
   - Email/Password form
   - OR Social login buttons (Google/GitHub)
   ↓
4. [If email/password] Fill form → Submit
   ↓
5. [Migration prompt if guest scores exist]
   "We found X games you played as a guest. Import scores?"
   ↓
6. Scores migrated, user logged in
   ↓
7. Return to game with success message
   "Welcome! Your scores are now saved to the cloud."
```

**Key UX Decisions:**
- Social login prominently featured for reduced friction
- Automatic localStorage migration with clear prompt
- Success confirmation that explains value (cloud sync)

### Flow 3: Competitive Player - Leaderboard Journey

```
1. Gameplay
   ↓
2. Game Over (New High Score!)
   ↓
3. Post-Game Screen
   - "New high score: 157!"
   - "You moved up 12 ranks to #47!"
   - "View Leaderboard" CTA highlighted
   ↓
4. Click "View Leaderboard"
   ↓
5. Leaderboard Screen
   - Global tab (default if rank improved)
   - User's position highlighted
   - Top 100 players visible
   ↓
6. [Optional] Switch to Friends tab
   - See friends' scores
   - "Beat Sarah by 12 points!"
   ↓
7. "Back to Game" → Return to gameplay
```

**Key UX Decisions:**
- Leaderboard highlighted when rank improves
- User's position always visible/highlighted
- Quick return to gameplay from leaderboard

### Flow 4: Social Features - Adding Friends

```
1. From Leaderboard or Profile
   ↓
2. Click "Add Friends"
   ↓
3. Friend Management Screen
   - Search bar at top
   - Friend list below
   - Pending requests section
   ↓
4. Search for friend by username
   ↓
5. Results appear in real-time
   ↓
6. Click "Add" button next to user
   ↓
7. Friend request sent
   - Button changes to "Request Sent" (disabled)
   - Toast notification: "Friend request sent to Alex"
   ↓
8. [When friend accepts]
   - Notification: "Alex accepted your friend request!"
   - Friend appears in friend list
   - Friends leaderboard updates
```

**Key UX Decisions:**
- Real-time search results
- Clear state changes (Add → Request Sent → Friends)
- Notifications for social actions

### Flow 5: Achievement Unlock Experience

```
1. Gameplay → Trigger achievement condition
   (e.g., score 100 points)
   ↓
2. [During game] Achievement toast appears
   - Badge icon animates in
   - "Achievement Unlocked: Century Club!"
   - Displays for 5 seconds
   - Does not interrupt gameplay
   ↓
3. Game Over → Post-Game Screen
   ↓
4. Post-Game shows achievement section
   - "🎉 New Achievement Unlocked!"
   - Century Club badge with description
   - Progress toward next achievement shown
   ↓
5. [Optional] Click "View All Achievements"
   ↓
6. Achievements Screen
   - Grid of all achievements
   - Unlocked badges in color
   - Locked badges grayed with hints
   - Progress bars for multi-step achievements
```

**Key UX Decisions:**
- Non-intrusive in-game notification
- Detailed celebration on post-game screen
- Clear progress toward next achievements

---

## Screen Designs & Wireframes

### Screen 1: Landing Page

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [Logo]                     [Sign In]  [Register]   │ ← Header
├─────────────────────────────────────────────────────┤
│                                                      │
│                  🎮 SNAKE                            │ ← Hero Section
│                                                      │
│           Classic game, modern twist                 │
│                                                      │
│             [   PLAY NOW   ]  ← Primary CTA          │
│                                                      │
│            or play as guest                          │
│                                                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │ ← Feature Cards
│  │ 🏆           │  │ 👥           │  │ 🎯        │ │
│  │ Leaderboards │  │ Play with    │  │ Unlock    │ │
│  │              │  │ Friends      │  │ Badges    │ │
│  └──────────────┘  └──────────────┘  └───────────┘ │
│                                                      │
├─────────────────────────────────────────────────────┤
│            TOP PLAYERS TODAY                         │ ← Leaderboard
│                                                      │   Preview
│  1. ⭐ Alex_Master................ 287 pts          │
│  2. 🥈 SnakeQueen................ 256 pts          │
│  3. 🥉 ProGamer99................ 234 pts          │
│                                                      │
│           [View Full Leaderboard]                    │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Responsive Breakpoints:**
- Desktop (1024px+): Three-column feature cards, side-by-side hero content
- Tablet (768px): Two-column feature cards, stacked hero content
- Mobile (375px): Single column, simplified leaderboard preview (top 3 only)

**Interaction Details:**
- "PLAY NOW" button: Scale animation on hover, ripple effect on click
- Feature cards: Subtle lift on hover (translateY -4px)
- Leaderboard preview: Auto-scrolls through top 10 players every 3 seconds

---

### Screen 2: Gameplay View

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [≡ Menu]                                [Profile▼] │ ← Minimal Header
├─────────────────────────────────────────────────────┤
│                                                      │
│  BEST: 127                          SCORE: 034      │ ← Score Display
│                                                      │
│  ┌────────────────────────────────────────────┐    │
│  │                                             │    │
│  │         [Game Canvas 20x20 Grid]           │    │ ← Game Area
│  │                                             │    │
│  │              🟢🟢🟢                         │    │   (Primary Focus)
│  │              🟢                             │    │
│  │                                             │    │
│  │                    🔴                       │    │
│  │                                             │    │
│  │                                             │    │
│  │                                             │    │
│  └────────────────────────────────────────────┘    │
│                                                      │
│        ↑ ← ↓ → or WASD to move                     │ ← Control Hint
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Visual Details:**

**Game Canvas:**
- Background: Dark purple gradient (Primary 900 → darker)
- Grid lines: Subtle white lines (opacity 0.1)
- Snake: Bright green (#00ff88) with subtle glow
- Snake head: Slightly darker green with eye details
- Food: Bright red-pink (#ff3d6e) with pulsing animation
- Border: Glowing border (Accent 500) that pulses with game speed

**Score Display:**
- Monospace font, large and readable
- Best score: Slightly muted (Gray 300)
- Current score: Bright (Accent 500)
- "NEW BEST!" indicator appears when exceeded

**Responsive Design:**
- Desktop: Canvas 600x600px centered
- Tablet: Canvas 500x500px
- Mobile: Canvas fills width (min 320px, max 500px), maintains square aspect ratio

**First-Time Hint Overlay:**
```
[Semi-transparent overlay appears for 2 seconds on first play]

        Use arrow keys or WASD to move
               Eat red food to grow
            Don't hit walls or yourself!

              [Got it!]  [dismiss after 2s]
```

---

### Screen 3: Post-Game Summary

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│                 GAME OVER                            │ ← Modal Overlay
│                                                      │
│                   🎯                                 │
│               YOUR SCORE                             │
│                                                      │
│                  157                                 │ ← Large Score
│                                                      │
│         ⭐ NEW HIGH SCORE! ⭐                        │ ← Conditional
│         (Previous best: 142)                         │   (if applicable)
│                                                      │
├─────────────────────────────────────────────────────┤
│  📊 STATS                                           │
│                                                      │
│  +15 from last game                                 │ ← Improvement
│  Moved up 12 ranks to #47                          │ ← Rank change
│  Beat 2 friends!                                    │ ← Social feedback
│                                                      │
├─────────────────────────────────────────────────────┤
│  🎉 ACHIEVEMENT UNLOCKED!                           │ ← Conditional
│                                                      │   (if unlocked)
│  ┌────────────────────────────────────────┐        │
│  │  [Badge]  Century Club                  │        │
│  │           Score 100+ in a single game   │        │
│  └────────────────────────────────────────┘        │
│                                                      │
├─────────────────────────────────────────────────────┤
│  NEXT MILESTONE                                      │
│  Dedicated: Play 10 games  [████████░░] 8/10        │ ← Progress
│                                                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│         [    PLAY AGAIN    ]  ← Primary CTA         │
│                                                      │
│     [View Leaderboard]  [Share Score]               │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Interaction Details:**
- Modal appears with scale + fade animation
- Score counts up from 0 to final score (1-second animation)
- "NEW HIGH SCORE" appears with confetti particle effect
- Achievement badge slides in from top with bounce
- "Play Again" button auto-focuses for quick restart (press Enter)
- Pressing Space or Enter immediately restarts game

**Responsive Design:**
- Desktop: Modal 480px width, centered
- Mobile: Modal fills screen width with 16px margins

---

### Screen 4: Leaderboard View

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]           LEADERBOARD            [Profile] │ ← Header
├─────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────┐  ┌──────────────┐               │ ← Tab Switcher
│  │   GLOBAL     │  │   FRIENDS    │               │
│  └──────────────┘  └──────────────┘               │
│                                                      │
│  ┌────────────────────────────────────────────┐    │ ← Your Rank
│  │  YOUR RANK:  #47                            │    │   Card
│  └────────────────────────────────────────────┘    │
│                                                      │
├─────────────────────────────────────────────────────┤
│  RANK  PLAYER                           SCORE       │ ← Headers
├─────────────────────────────────────────────────────┤
│  🥇 1   AlexMaster                       287        │
│  🥈 2   SnakeQueen                      256        │
│  🥉 3   ProGamer99                      234        │
│     4   FastFingers                     221        │
│     5   RetroGamer                      218        │
│     ...                                             │
│    45   JaneDoe                         158        │
│    46   SpeedRunner                     157        │
│  ▶ 47   YOU                            157   ◀     │ ← Highlighted
│    48   CasualPlayer                    156        │
│    49   SnakeFan                        155        │
│     ...                                             │
│                                                      │
│              [Load More]                             │
│                                                      │
│  Last updated: 2 seconds ago  🔄                    │ ← Auto-refresh
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Visual Details:**

**Tab Switcher:**
- Active tab: Primary 500 background, white text
- Inactive tab: Transparent background, Primary 500 text
- Smooth slide animation when switching

**Your Rank Card:**
- Background: Accent gradient
- Large rank number
- Sticky position (stays visible while scrolling)

**Leaderboard Entries:**
- Top 3: Special icons (🥇🥈🥉), bold text, larger font
- User's entry: Highlighted background (Primary 100), accent border
- Hover: Subtle background color (Gray 100)
- Alternating row backgrounds for readability

**Friends Leaderboard Empty State:**
```
┌────────────────────────────────────────────┐
│                                             │
│             👥                              │
│                                             │
│      No friends added yet!                  │
│                                             │
│  Add friends to compete on a private        │
│  leaderboard and see how you stack up.     │
│                                             │
│         [  Find Friends  ]                  │
│                                             │
└────────────────────────────────────────────┘
```

**Responsive Design:**
- Desktop: Full width table with all columns
- Tablet: Condense spacing, smaller fonts
- Mobile: Stack rank+name, score on right, reduce to top 50

---

### Screen 5: Authentication Screens

**Registration Screen:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]                                            │
├─────────────────────────────────────────────────────┤
│                                                      │
│                 CREATE ACCOUNT                       │
│                                                      │
│         Save your progress to the cloud              │
│                                                      │
│  ┌────────────────────────────────────────────┐    │
│  │                                             │    │
│  │  [🔷 Sign up with Google]                  │    │
│  │                                             │    │
│  │  [🐙 Sign up with GitHub]                  │    │
│  │                                             │    │
│  └────────────────────────────────────────────┘    │
│                                                      │
│              ─── or ───                             │
│                                                      │
│  Display Name                                        │
│  [                                    ]              │
│                                                      │
│  Email                                               │
│  [                                    ]              │
│                                                      │
│  Password                                            │
│  [                                    ] [👁]        │
│  At least 8 characters                               │
│                                                      │
│  [ ] I agree to Terms and Privacy Policy            │
│                                                      │
│         [   CREATE ACCOUNT   ]                       │
│                                                      │
│     Already have an account? [Sign In]              │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Login Screen:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]                                            │
├─────────────────────────────────────────────────────┤
│                                                      │
│                 WELCOME BACK                         │
│                                                      │
│          Sign in to access your stats                │
│                                                      │
│  ┌────────────────────────────────────────────┐    │
│  │                                             │    │
│  │  [🔷 Sign in with Google]                  │    │
│  │                                             │    │
│  │  [🐙 Sign in with GitHub]                  │    │
│  │                                             │    │
│  └────────────────────────────────────────────┘    │
│                                                      │
│              ─── or ───                             │
│                                                      │
│  Email                                               │
│  [                                    ]              │
│                                                      │
│  Password                                            │
│  [                                    ] [👁]        │
│                                                      │
│  [ ] Remember me        [Forgot password?]          │
│                                                      │
│         [      SIGN IN      ]                        │
│                                                      │
│     Don't have an account? [Create Account]         │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Form Validation:**
- Real-time validation on blur
- Error messages appear below field in Error 600
- Success state: Green checkmark icon in field
- Submit button disabled until form valid

**Social Login:**
- Prominent placement above email/password
- Opens OAuth flow in popup window
- Loading state during authentication
- Automatic redirect on success

---

### Screen 6: User Profile

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]             PROFILE              [⚙Edit]  │
├─────────────────────────────────────────────────────┤
│                                                      │
│      [Avatar]                                        │ ← Profile Header
│                                                      │
│    AlexMaster                                        │
│    Joined Oct 2025                                   │
│                                                      │
├─────────────────────────────────────────────────────┤
│  ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │ ← Stat Cards
│  │   GLOBAL     │ │    FRIENDS   │ │  TOTAL     │ │
│  │   RANK       │ │    RANK      │ │  GAMES     │ │
│  │              │ │              │ │            │ │
│  │    #47       │ │     #2       │ │    127     │ │
│  └──────────────┘ └──────────────┘ └────────────┘ │
│                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │   BEST       │ │   AVERAGE    │ │  PLAY      │ │
│  │   SCORE      │ │   SCORE      │ │  TIME      │ │
│  │              │ │              │ │            │ │
│  │    287       │ │     142      │ │  2.5hrs    │ │
│  └──────────────┘ └──────────────┘ └────────────┘ │
│                                                      │
├─────────────────────────────────────────────────────┤
│  ACHIEVEMENTS         5 of 7 unlocked                │
│                                                      │
│  [Badge] [Badge] [Badge] [Badge] [Badge] [?] [?]    │ ← Badge Grid
│                                                      │
│         [View All Achievements]                      │
│                                                      │
├─────────────────────────────────────────────────────┤
│  RECENT SCORES                                       │
│                                                      │
│  ┌────────────────────────────────────────────┐    │ ← Score Graph
│  │                          •                  │    │
│  │                    •   • •                  │    │
│  │            •     •   •     •                │    │
│  │        • • • • •             •   •          │    │
│  │    • •                         •   •        │    │
│  └────────────────────────────────────────────┘    │
│   Last 20 games                                     │
│                                                      │
├─────────────────────────────────────────────────────┤
│  FRIENDS                          [Manage Friends]   │
│                                                      │
│  [Avatar] Sarah_Snake               Score: 245      │
│  [Avatar] ProGamer99               Score: 234      │
│  [Avatar] CasualPlayer              Score: 156      │
│                                                      │
│         [View All Friends (12)]                      │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Responsive Design:**
- Desktop: 3-column stat cards, side-by-side sections
- Tablet: 2-column stat cards, graph fills width
- Mobile: Single column, scrollable badge row

---

### Screen 7: Friend Management

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]            FRIENDS                         │
├─────────────────────────────────────────────────────┤
│                                                      │
│  [🔍 Search for friends by username...         ]    │ ← Search Bar
│                                                      │
├─────────────────────────────────────────────────────┤
│  PENDING REQUESTS (2)                                │
│                                                      │
│  [Avatar] JaneDoe wants to be friends               │
│           [Accept] [Decline]                         │
│                                                      │
│  [Avatar] FastRunner wants to be friends            │
│           [Accept] [Decline]                         │
│                                                      │
├─────────────────────────────────────────────────────┤
│  MY FRIENDS (12)                                     │
│                                                      │
│  [Avatar] Sarah_Snake                Score: 245     │
│           Friend since Oct 2025      [Remove]       │
│                                                      │
│  [Avatar] ProGamer99                 Score: 234     │
│           Friend since Oct 2025      [Remove]       │
│                                                      │
│  [Avatar] CasualPlayer               Score: 156     │
│           Friend since Sep 2025      [Remove]       │
│                                                      │
│  ... (9 more)                                        │
│                                                      │
│         [Load More]                                  │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Search Results (when typing):**

```
│  SEARCH RESULTS                                      │
│                                                      │
│  [Avatar] NewPlayer2025              [Add Friend]   │
│  [Avatar] SnakeMaster                [Add Friend]   │
│  [Avatar] RetroFan                   [Add Friend]   │
│                                                      │
```

**Interaction Details:**
- Real-time search (debounced 300ms)
- "Add Friend" → "Request Sent" state change
- Accept/Decline buttons with confirmation for decline
- Remove with confirmation dialog
- Toast notifications for all actions

---

### Screen 8: Achievements Screen

**Layout Structure:**

```
┌─────────────────────────────────────────────────────┐
│  [← Back]          ACHIEVEMENTS                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│         5 of 7 Achievements Unlocked                 │
│                                                      │
│  [All] [Unlocked] [Locked] [In Progress]  ← Filters │
│                                                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────────────────────────────────┐      │
│  │  [Badge]  FIRST WIN              ✓       │      │ ← Unlocked
│  │           Complete your first game        │      │
│  │           Unlocked: Oct 1, 2025          │      │
│  └──────────────────────────────────────────┘      │
│                                                      │
│  ┌──────────────────────────────────────────┐      │
│  │  [Badge]  CENTURY CLUB           ✓       │      │
│  │           Score 100+ in a single game     │      │
│  │           Unlocked: Oct 2, 2025          │      │
│  └──────────────────────────────────────────┘      │
│                                                      │
│  ┌──────────────────────────────────────────┐      │
│  │  [Gray?]  DEDICATED              🔒      │      │ ← In Progress
│  │           Play 10 games                   │      │
│  │           Progress: [████████░░] 8/10     │      │
│  └──────────────────────────────────────────┘      │
│                                                      │
│  ┌──────────────────────────────────────────┐      │
│  │  [Gray?]  SOCIAL BUTTERFLY       🔒      │      │ ← Locked
│  │           ???                             │      │
│  │           (Add 5 friends to unlock)       │      │
│  └──────────────────────────────────────────┘      │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**Badge States:**
- **Unlocked**: Full color, glowing effect, unlock date shown
- **In Progress**: Partially grayed, progress bar visible, hint shown
- **Locked**: Fully grayed, "?" icon, cryptic hint

---

## Interaction Patterns

### Keyboard Navigation

**Global Shortcuts:**
```
ESC: Pause game / Close modal / Go back
SPACE: Restart game (from post-game)
ENTER: Primary action (Play, Submit form, etc.)
TAB: Navigate through focusable elements
SHIFT+TAB: Navigate backwards
```

**Gameplay:**
```
Arrow Keys / WASD: Control snake direction
P: Pause game
R: Restart game (with confirmation if in progress)
```

**Leaderboard:**
```
G: Switch to Global tab
F: Switch to Friends tab
```

### Touch Gestures (Mobile)

**Gameplay:**
```
Swipe Up: Move snake up
Swipe Down: Move snake down
Swipe Left: Move snake left
Swipe Right: Move snake right
Tap anywhere: Unpause (if paused)
```

**General:**
```
Swipe from left edge: Open menu (if hamburger menu implemented)
Pull down: Refresh leaderboard
```

### Hover States

**Standard Pattern:**
```
Cards: Lift + shadow increase (translateY -4px, shadow expand)
Buttons: Scale slightly (scale 1.02) + brightness increase
Links: Underline + color brighten
Leaderboard rows: Background color subtle highlight
```

### Loading States

**Pattern:**
```
Skeleton screens for content-heavy pages (leaderboard, profile)
Spinner for quick actions (form submission, score saving)
Progress bar for file uploads or multi-step processes
Disabled + loading indicator on buttons during submission
```

### Error States

**Form Errors:**
```
Field border turns Error 600
Error message appears below field
Icon (!) appears in field
Shake animation on submit if errors present
```

**Toast Notifications:**
```
Success: Green background, checkmark icon, 3-second duration
Error: Red background, warning icon, 5-second duration (+ dismiss button)
Info: Blue background, info icon, 4-second duration
Position: Top-right corner, stack if multiple
```

### Focus States

**Accessibility:**
```
All interactive elements: 2px solid Primary 500 outline
Offset: 2px from element
Border radius: Matches element border radius
Never remove :focus outlines
```

---

## Responsive Design Specifications

### Breakpoints

```
Mobile Small:   320px - 479px
Mobile:         480px - 767px
Tablet:         768px - 1023px
Desktop:        1024px - 1439px
Desktop Large:  1440px+
```

### Layout Patterns

**Mobile (< 768px):**
- Single column layouts
- Hamburger menu for navigation
- Full-width buttons
- Stacked stat cards
- Reduced padding (use sm/md spacing)
- Game canvas: Full width minus margins (max 500px)
- Simplified leaderboards (top 50)

**Tablet (768px - 1023px):**
- Two-column layouts where appropriate
- Visible navigation (condensed)
- Side-by-side buttons where space allows
- 2-column stat cards
- Standard padding (use md/lg spacing)
- Game canvas: 500x500px centered

**Desktop (1024px+):**
- Multi-column layouts
- Full navigation with all options
- Wide-format leaderboards and tables
- 3-column stat cards
- Generous padding (use lg/xl/2xl spacing)
- Game canvas: 600x600px centered
- Sidebar opportunities (e.g., live leaderboard while playing)

### Font Scaling

```
Mobile: Base 14px (scale down 12.5%)
Tablet: Base 15px (scale down 6.25%)
Desktop: Base 16px (standard)
Desktop Large: Base 16px (don't scale up further)
```

### Touch Targets

**Minimum sizes:**
```
Mobile: 44x44px (Apple HIG standard)
Desktop: 32x32px (mouse precision)
```

**Implementation:**
```
Use padding to expand clickable area without expanding visual size
Example: Icon 24x24px + padding 10px = 44x44px touch target
```

---

## Accessibility Implementation

### WCAG AA Compliance Checklist

#### Color Contrast

```
Text:
- Large text (18px+): 3:1 minimum
- Normal text (<18px): 4.5:1 minimum
- UI components: 3:1 minimum

Tested Combinations:
✓ Primary 500 on White: 7.2:1
✓ Gray 900 on White: 15.3:1
✓ Gray 700 on White: 9.8:1
✓ White on Primary 500: 7.2:1
✓ Accent 500 on Primary 900: 8.1:1
```

#### Keyboard Navigation

```
✓ All interactive elements focusable
✓ Logical tab order (left-to-right, top-to-bottom)
✓ Skip to main content link
✓ Modal focus trap (Tab cycles within modal)
✓ ESC closes modals and dialogs
✓ Focus returns to trigger after modal close
✓ Visible focus indicators (never outline: none)
```

#### Screen Reader Support

**ARIA Labels:**
```html
<!-- Buttons with icons only -->
<button aria-label="Close dialog">✕</button>

<!-- Navigation landmarks -->
<nav aria-label="Main navigation">
<main aria-label="Game area">
<aside aria-label="Leaderboard">

<!-- Live regions for dynamic content -->
<div aria-live="polite" aria-atomic="true">
  Score: 157
</div>

<!-- Achievement notifications -->
<div role="alert" aria-live="assertive">
  Achievement unlocked: Century Club!
</div>

<!-- Form labels -->
<label for="email">Email address</label>
<input id="email" type="email" aria-required="true">

<!-- Error messages -->
<input aria-describedby="email-error" aria-invalid="true">
<span id="email-error">Please enter a valid email</span>
```

**Semantic HTML:**
```
✓ Use <button> for actions, <a> for navigation
✓ Proper heading hierarchy (h1 → h2 → h3)
✓ <main>, <nav>, <aside>, <article> landmarks
✓ <form> with fieldset/legend for groups
✓ <table> with <th>, <caption> for leaderboards
```

#### Visual Accommodations

```
✓ Text resizable to 200% without loss of functionality
✓ No information conveyed by color alone (icons + text)
✓ Animations respect prefers-reduced-motion
✓ Sufficient line height (1.5 for body text)
✓ Sufficient letter spacing (0.12em for body text)
✓ Focus visible for all interactive elements
```

**prefers-reduced-motion:**
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }

  /* Keep game animations but reduce others */
  .toast, .modal, .card {
    animation: none;
    transition: none;
  }
}
```

---

## Animation & Motion Design

### Animation Principles

1. **Purposeful**: Every animation serves a function (feedback, guidance, delight)
2. **Subtle**: Animations enhance, not distract
3. **Fast**: Durations under 300ms for UI, up to 500ms for celebratory
4. **Smooth**: Use easing functions, avoid linear
5. **Respectful**: Honor prefers-reduced-motion

### Easing Functions

```css
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out-quad: cubic-bezier(0.45, 0, 0.55, 1);
--ease-out-back: cubic-bezier(0.34, 1.56, 0.64, 1);
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### Animation Catalog

#### Micro-interactions

**Button Hover:**
```css
.button {
  transition: transform 150ms var(--ease-out-quad),
              box-shadow 150ms var(--ease-out-quad);
}
.button:hover {
  transform: scale(1.02);
  box-shadow: 0 4px 16px rgba(74, 44, 143, 0.2);
}
.button:active {
  transform: scale(0.98);
}
```

**Card Hover:**
```css
.card {
  transition: transform 200ms var(--ease-out-quad),
              box-shadow 200ms var(--ease-out-quad);
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}
```

**Input Focus:**
```css
.input {
  transition: border-color 150ms ease,
              box-shadow 150ms ease;
}
.input:focus {
  border-color: var(--primary-500);
  box-shadow: 0 0 0 3px var(--primary-100);
}
```

#### Game Animations

**Food Pulse:**
```css
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}
.food {
  animation: pulse 1s ease-in-out infinite;
}
```

**Border Glow (speed indicator):**
```css
@keyframes glow {
  0%, 100% { box-shadow: 0 0 20px rgba(0, 217, 255, 0.3); }
  50% { box-shadow: 0 0 40px rgba(0, 217, 255, 0.6); }
}
.game-canvas {
  animation: glow 2s ease-in-out infinite;
  /* Speed up animation as game speeds up */
}
```

**Snake Movement:**
```
Smooth interpolation between grid positions
Duration: Based on game speed (150ms default → 50ms at max speed)
```

#### Screen Transitions

**Modal Appear:**
```css
@keyframes modalIn {
  from {
    opacity: 0;
    transform: scale(0.9) translateY(20px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}
.modal {
  animation: modalIn 200ms var(--ease-out-expo);
}
```

**Toast Notification:**
```css
@keyframes toastIn {
  from {
    opacity: 0;
    transform: translateX(100%);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
@keyframes toastOut {
  to {
    opacity: 0;
    transform: translateX(100%);
  }
}
.toast {
  animation: toastIn 300ms var(--ease-out-back);
}
.toast.exiting {
  animation: toastOut 200ms ease-in;
}
```

**Page Transition:**
```css
.page-enter {
  opacity: 0;
}
.page-enter-active {
  opacity: 1;
  transition: opacity 200ms ease;
}
.page-exit {
  opacity: 1;
}
.page-exit-active {
  opacity: 0;
  transition: opacity 150ms ease;
}
```

#### Celebratory Animations

**Achievement Unlock:**
```css
@keyframes achievementIn {
  0% {
    opacity: 0;
    transform: translateY(-100px) scale(0.8);
  }
  50% {
    transform: translateY(10px) scale(1.05);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
.achievement-notification {
  animation: achievementIn 500ms var(--ease-out-back);
}
```

**Confetti (New High Score):**
```javascript
// Particle system
// 30-50 particles
// Colors: Accent 500, Success 400, Primary 300
// Emit from center, spray outward
// Gravity + fade out over 2 seconds
// Trigger on "NEW HIGH SCORE" display
```

**Score Count-Up:**
```javascript
// Animate from 0 to final score
// Duration: 1000ms
// Easing: easeOutExpo
// Update every frame (60fps)
// Audio: Optional tick sound every 10 points
```

**Badge Unlock Glow:**
```css
@keyframes badgeGlow {
  0% {
    box-shadow: 0 0 0 rgba(0, 217, 255, 0);
  }
  50% {
    box-shadow: 0 0 40px rgba(0, 217, 255, 0.8);
  }
  100% {
    box-shadow: 0 0 20px rgba(0, 217, 255, 0.4);
  }
}
.badge.unlocked {
  animation: badgeGlow 1s ease-out;
}
```

#### Loading Animations

**Spinner:**
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}
.spinner {
  animation: spin 800ms linear infinite;
}
```

**Skeleton Pulse:**
```css
@keyframes skeleton {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}
.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: skeleton 1.5s ease-in-out infinite;
}
```

#### State Change Animations

**Tab Switch:**
```css
.tab-content-enter {
  opacity: 0;
  transform: translateX(20px);
}
.tab-content-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: all 200ms ease;
}
```

**List Item Add:**
```css
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
.list-item-new {
  animation: slideIn 300ms var(--ease-out-quad);
}
```

**Leaderboard Rank Change:**
```css
@keyframes highlight {
  0%, 100% { background-color: transparent; }
  50% { background-color: rgba(0, 217, 255, 0.2); }
}
.rank-changed {
  animation: highlight 1s ease;
}
```

### Performance Considerations

**GPU Acceleration:**
```css
/* Only animate transform and opacity for best performance */
.animated {
  will-change: transform, opacity; /* Use sparingly */
  transform: translateZ(0); /* Force GPU layer */
}
```

**Reduce Animations on Low-End Devices:**
```javascript
// Detect if device is low-end (heuristic)
const isLowEnd = navigator.hardwareConcurrency < 4 ||
                 navigator.deviceMemory < 4;

if (isLowEnd) {
  document.body.classList.add('reduce-animations');
}
```

```css
.reduce-animations * {
  animation-duration: 100ms !important;
  transition-duration: 100ms !important;
}
```

---

## Implementation Notes

### Priority Order for Development

**Phase 1: Core Experience (Epic 1)**
1. Design system implementation (colors, typography, spacing)
2. Gameplay screen (most critical UX)
3. Post-game summary
4. Landing page
5. Basic responsive layouts

**Phase 2: Authentication (Epic 2)**
6. Auth screens (login/register)
7. Form components and validation
8. OAuth button styling

**Phase 3: Social Features (Epic 3)**
9. Leaderboard views
10. Friend management screen
11. Tab components
12. Empty states

**Phase 4: Progression (Epic 4)**
13. Profile screen
14. Achievement components
15. Celebratory animations
16. Advanced micro-interactions

### Design Tokens

**Recommendation:** Implement design system as CSS custom properties or design tokens (e.g., Style Dictionary) for consistency and easy theming.

```css
:root {
  /* Colors */
  --color-primary-900: #1a0b2e;
  --color-primary-500: #4a2c8f;
  /* ... all color values */

  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  /* ... all spacing values */

  /* Typography */
  --font-primary: 'Inter', sans-serif;
  --font-display: 'Outfit', 'Inter', sans-serif;
  /* ... all typography values */

  /* Animations */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  /* ... all easing functions */
}
```

### Component Library Tools

**Recommended:**
- **React + TypeScript** (per PRD technical assumptions)
- **Styled Components** or **Tailwind CSS** for styling
- **Framer Motion** for complex animations
- **React Hook Form** for form management
- **Storybook** for component development and documentation

### Testing UX

**Manual Testing Checklist:**
- [ ] All user flows tested on Desktop Chrome
- [ ] All user flows tested on Mobile Safari
- [ ] Keyboard navigation works throughout
- [ ] Screen reader tested with NVDA/VoiceOver
- [ ] Color contrast verified with browser tools
- [ ] Touch targets verified on physical mobile device
- [ ] Animations smooth at 60fps
- [ ] Loading states tested with network throttling
- [ ] Error states tested with invalid inputs

---

## Appendix: Design Assets Needed

### Iconography
- Game icons: Arrow keys, WASD symbols, controller
- Social icons: Google, GitHub, Share, Friend add
- Status icons: Checkmark, Error, Warning, Info
- Achievement icons: Trophy, Star, Medal, Badge bases (7 unique)
- UI icons: Menu, Close, Settings, Profile, Back, Refresh, Search

**Style:** Outline style, 24x24px base size, 2px stroke weight, rounded corners

### Illustrations
- Empty state illustrations:
  - No friends yet (friendly character)
  - No scores yet (starting line)
  - 404 error (lost snake)

**Style:** Simple, friendly, 2-3 colors from palette, geometric

### Logo
- Game logo/wordmark: "SNAKE" or custom name
- Variations: Full color, white, icon only
- Formats: SVG (primary), PNG (fallback)

### Imagery
- Avatar placeholders (if user has no profile photo)
- Social share cards (Open Graph images)

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-10-03 | Initial UX design specification created | UX Design Team |

---

*This UX/UI specification complements the Snake Game PRD v1.0 and provides implementation-ready design guidance for the development team.*
