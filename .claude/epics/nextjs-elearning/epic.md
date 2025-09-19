---
name: nextjs-elearning
status: backlog
created: 2025-09-19T14:03:16Z
progress: 0%
prd: .claude/prds/nextjs-elearning.md
github: https://github.com/DamQuangKhoa/test-ccpm/issues/2
---

# Epic: NextJS E-Learning Platform

## Overview

Implementation of a technical skills e-learning platform using NextJS 14+, Supabase for backend services, and Stripe for payments. The platform supports role-based access (Guest, Learner, Creator, Operator, Admin) with course creation, interactive assessments, and progress tracking. Focus on simplicity and leveraging existing Supabase features to minimize custom implementation.

## Architecture Decisions

**Frontend Framework**: NextJS 14+ with App Router for modern React patterns and built-in optimization
**Styling**: Tailwind CSS for utility-first styling and rapid UI development
**Database & Auth**: Supabase for PostgreSQL database, authentication, and real-time subscriptions
**Payment Processing**: Stripe for secure payment handling and subscription management
**State Management**: React Context + useReducer for complex state, React Query for server state
**Content Storage**: Supabase Storage for course materials and user uploads
**Code Execution**: Sandboxed iframe with CodeMirror for interactive exercises

**Key Design Patterns**:
- Server Components for SEO and performance
- Row Level Security (RLS) in Supabase for data access control
- Optimistic updates for better UX
- Progressive enhancement for accessibility

## Technical Approach

### Frontend Components
- **Authentication**: Leverage Supabase Auth UI components with custom styling
- **Course Builder**: Drag-and-drop interface using React DND
- **Rich Text Editor**: TipTap editor with code syntax highlighting
- **Interactive Exercises**: CodeMirror with live preview in sandboxed environment
- **Quiz System**: Dynamic form generation with validation
- **Progress Tracking**: Real-time updates via Supabase subscriptions

### Backend Services
**Database Schema (Supabase)**:
- Users (extends Supabase auth.users)
- Courses (id, title, description, creator_id, price, status)
- Modules (course_id, title, order, content_type)
- Enrollments (user_id, course_id, progress, completed_at)
- Assessments (module_id, questions, scoring_rules)
- User_Progress (user_id, module_id, completed, score)

**API Routes (NextJS)**:
- `/api/courses` - CRUD operations with RLS
- `/api/enrollments` - Enrollment management
- `/api/payments` - Stripe webhook handling
- `/api/progress` - Progress tracking and analytics

### Infrastructure
- **Deployment**: Vercel for NextJS hosting with edge functions
- **CDN**: Vercel's built-in CDN for static assets
- **Database**: Supabase hosted PostgreSQL with automatic backups
- **File Storage**: Supabase Storage with CDN delivery
- **Monitoring**: Vercel Analytics + Supabase Dashboard

## Implementation Strategy

**Phase 1 - Foundation (Week 1-2)**
Set up core infrastructure and basic user flows

**Phase 2 - Course Management (Week 3-4)**
Implement course creation and content management

**Phase 3 - Learning Experience (Week 5-6)**
Build student experience with assessments and progress tracking

**Phase 4 - Monetization (Week 7-8)**
Add payment processing and creator revenue sharing

**Risk Mitigation**:
- Use Supabase RLS extensively to avoid custom permission logic
- Leverage NextJS built-in features (Image, Link, etc.) for optimization
- Start with simple content types, add complexity gradually
- Use Stripe's prebuilt components to reduce payment implementation risk

## Task Breakdown Preview

High-level task categories (≤10 total):

- [ ] **Database Schema & Auth Setup**: Supabase project setup, user roles, RLS policies
- [ ] **Core UI Framework**: NextJS project setup, Tailwind config, base components
- [ ] **Authentication Flow**: Login/signup with Supabase Auth, role management
- [ ] **Course Creation System**: Course builder interface, content upload, draft management
- [ ] **Learning Interface**: Course browsing, enrollment flow, content consumption
- [ ] **Assessment Engine**: Quiz builder, interactive exercises, automated grading
- [ ] **Progress Tracking**: User progress, certificates, completion tracking
- [ ] **Payment Integration**: Stripe setup, course pricing, revenue sharing
- [ ] **Admin Dashboard**: User management, content moderation, analytics
- [ ] **Testing & Deployment**: E2E tests, performance optimization, production deployment

## Dependencies

**External Services**:
- Supabase project provisioning and configuration
- Stripe account setup and webhook configuration
- Domain setup and SSL certificates (production)
- Email service configuration (Supabase Auth emails)

**Development Dependencies**:
- Code execution sandbox implementation decision
- Rich text editor integration (TipTap setup)
- File upload size limits and storage policies
- Payment flow testing environment

**Internal Dependencies**:
- UI/UX design system and component library
- Content moderation workflows and guidelines
- Legal compliance (terms of service, privacy policy)
- Customer support processes and documentation

## Success Criteria (Technical)

**Performance Benchmarks**:
- First Contentful Paint < 1.5s
- Time to Interactive < 3s
- Core Web Vitals passing (LCP, FID, CLS)
- 99.5% uptime (Vercel + Supabase SLA)

**Quality Gates**:
- 90%+ test coverage for critical paths
- Zero critical security vulnerabilities
- WCAG 2.1 AA accessibility compliance
- Cross-browser compatibility (Chrome, Firefox, Safari, Edge)

**Acceptance Criteria**:
- All user roles can authenticate and access appropriate content
- Creators can build courses with all specified content types
- Learners can enroll, consume content, and track progress
- Payment flows work end-to-end with proper error handling
- Admin can manage users and moderate content effectively

## Estimated Effort

**Overall Timeline**: 8 weeks for MVP (2-3 developers)

**Critical Path Items**:
1. Database schema and RLS policies (Week 1)
2. Authentication and role management (Week 1-2)
3. Course creation interface (Week 3-4)
4. Interactive exercise sandbox (Week 5)
5. Payment integration and testing (Week 7)

**Resource Requirements**:
- 2 Full-stack developers (NextJS + Supabase experience)
- 1 UI/UX designer (part-time, weeks 1-4)
- DevOps support for production deployment
- QA testing for payment flows and security

**Risk Buffer**: 2-week buffer built into 8-week estimate for integration challenges and payment testing complexity.

## Tasks Created
- [ ] #10 - Payment Integration (parallel: false)
- [ ] #11 - Admin Dashboard (parallel: true)
- [ ] #12 - Testing & Deployment (parallel: false)
- [ ] #3 - Database Schema & Auth Setup (parallel: false)
- [ ] #4 - Core UI Framework (parallel: true)
- [ ] #5 - Authentication Flow (parallel: false)
- [ ] #6 - Course Creation System (parallel: false)
- [ ] #7 - Learning Interface (parallel: false)
- [ ] #8 - Assessment Engine (parallel: false)
- [ ] #9 - Progress Tracking (parallel: false)

Total tasks:       10
Parallel tasks:        2
Sequential tasks: 8
