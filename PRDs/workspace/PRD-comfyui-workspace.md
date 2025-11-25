# PRD: ComfyUI Workspace

**Status**: Draft
**Author**: ORKHAN
**Created**: 2025-11-25
**Last Updated**: 2025-11-25

---

## Executive Summary

ComfyUI Workspace introduces a comprehensive project management system for ComfyUI Cloud, enabling users to organize workflows, generated media, uploaded assets, and models into structured projects. This addresses the critical pain point where users currently have no way to save, organize, or manage their work beyond manual downloads and external tools like Google Drive.

---

## Problem Statement

### The Problem

ComfyUI Cloud users have no way to:
- Save files, access recents, or maintain drafts
- Organize work into projects - everything lives in a single editor
- Manage generated media, uploaded assets, and models in a centralized location
- Share workflows and assets with others (currently resorting to Google Drive)

Users are forced to download everything to their computers, use external tools (Google Drive, Notion, screenshots), and lack any project-focused workflow.

### Impact

- **Poor user experience**: Users cannot find or organize their work
- **Lost work**: No save functionality means work can be lost
- **Inefficient workflows**: Manual export/import of JSON files
- **Collaboration blocked**: No way to share work with others
- **Churn risk**: Users may abandon the platform for alternatives with better organization

### Opportunity

Solving this creates a foundation for:
- Sticky user engagement through saved projects
- Future team collaboration features (Phase 2)
- Enterprise organization features (Phase 3)
- Competitive parity with tools like Figma that users expect

---

## Goals & Non-Goals

### Goals
- [ ] Enable users to create, organize, and manage projects
- [ ] Provide a centralized location for workflows, assets, and models within projects
- [ ] Implement intuitive navigation between workspace, projects, and editor
- [ ] Support recents, favorites, and search for quick access
- [ ] Enable public link sharing for view/duplicate access
- [ ] Create a polished, Figma-like experience matching ComfyUI design patterns
- [ ] Deliver a testable frontend prototype with mock data

### Non-Goals (Phase 1)
- Team collaboration and sharing permissions (Phase 2)
- Organization/enterprise features (Phase 3)
- Desktop app sync functionality (Phase 2)
- Library Hub for teams/organizations (Phase 2)
- Backend API integration (prototype only)
- Real-time collaboration
- Version history for workflows

---

## User Personas

### Primary User: Individual Creator

- **Who**: Solo ComfyUI user creating AI-generated content (images, videos)
- **Need**: Organize multiple projects with different workflows and generated outputs
- **Current Pain**: Everything in one editor, downloads to computer, uses Google Drive/Notion as workaround
- **Goal**: Professional project organization similar to Figma

### Future Personas (Out of Phase 1 Scope)
- Team Member (Phase 2)
- Team Admin (Phase 2)
- Organization Admin (Phase 3)

---

## User Stories

### Core Stories

| ID | Story | Acceptance Criteria | Priority |
|----|-------|---------------------|----------|
| US-01 | As a creator, I want to create projects so that I can organize my work | Can create project with name, see it in dashboard, open in editor | P0 |
| US-02 | As a creator, I want to see all my projects in a dashboard so that I can find my work | Dashboard shows grid/list of projects with thumbnails, names, metadata | P0 |
| US-03 | As a creator, I want to create multiple workflows within a project so that I can iterate on ideas | Can add new workflow pages, see them in sidebar, switch between them | P0 |
| US-04 | As a creator, I want my generated media auto-saved so that I don't lose outputs | Generated images/videos automatically appear in project's Generated Media folder | P0 |
| US-05 | As a creator, I want to upload assets to my project so that I can reference them in workflows | Can upload images, models (LoRAs), see them in Assets tab | P0 |
| US-06 | As a creator, I want to search across projects and assets so that I can find things quickly | Search returns matching projects, workflows, assets, tags | P0 |
| US-07 | As a creator, I want to star/favorite projects so that I can access important work quickly | Can star projects, see them in Starred section of sidebar | P1 |
| US-08 | As a creator, I want to see recently opened items so that I can continue where I left off | Recents section shows recently opened projects and edited workflows | P0 |
| US-09 | As a creator, I want to share a public link so that others can view my work | Can generate public link, viewers can see read-only canvas and duplicate to their workspace | P1 |
| US-10 | As a creator, I want to organize assets in folders so that I can keep things tidy | Can create folders within projects, drag assets between folders | P1 |
| US-11 | As a creator, I want to delete projects and recover them so that I don't lose work accidentally | Deleted items go to Trash, can restore within 30 days | P1 |
| US-12 | As a creator, I want to duplicate projects so that I can use them as templates | Duplicate copies all workflows, assets, models, folder structure | P1 |
| US-13 | As a creator, I want auto-save so that I never lose work | Changes save automatically as user works | P0 |
| US-14 | As a new user, I want to see a sample project so that I understand how to use the feature | Sample project with example workflow, folders, files available | P1 |
| US-15 | As a creator, I want to choose from templates when creating a project so that I can start faster | Template picker shows available templates, basic workflow starters | P1 |

---

## Functional Requirements

### Must Have (P0)

**Workspace & Dashboard**
- [ ] Project dashboard as primary entry point after sign-in
- [ ] Left sidebar navigation: All Projects, Recents, Starred, Drafts, Trash
- [ ] Content area with grid and list view toggle
- [ ] Project cards showing: thumbnail, name, last edited, workflow count, asset count, tags
- [ ] Action buttons for common operations

**Project Management**
- [ ] Create new project
- [ ] Rename project
- [ ] Delete project (moves to Trash)
- [ ] Open project in editor

**Editor Integration**
- [ ] Home button returns to workspace dashboard
- [ ] Project tabs across top (Figma-style)
- [ ] Workflows sidebar tab showing workflow pages within project
- [ ] Assets sidebar tab showing project assets
- [ ] Create new workflow within project
- [ ] Switch between workflows in sidebar

**Asset Management**
- [ ] Auto-save generated media to "Generated Media" folder
- [ ] Upload assets (images, models/LoRAs)
- [ ] Preview assets
- [ ] Download assets
- [ ] Delete assets

**Navigation & Search**
- [ ] Global search across projects, workflows, assets, tags
- [ ] Recently opened projects list
- [ ] Recently edited workflows list

**Data & Save**
- [ ] Auto-save all changes
- [ ] Drafts section for workflows without a project (migration path)

### Should Have (P1)

**Project Management**
- [ ] Duplicate project (copies everything)
- [ ] Archive project
- [ ] Star/favorite project
- [ ] Add description to project
- [ ] Add tags to project
- [ ] Set cover image for project

**Organization**
- [ ] Create folders within projects
- [ ] Drag and drop assets between folders
- [ ] Drag and drop workflows between projects
- [ ] Reorder workflows and projects
- [ ] Multi-select for bulk actions (delete, move)

**Filtering**
- [ ] Filter by date (created, modified)
- [ ] Filter by type (workflows, images, models)
- [ ] Filter by tags

**Sharing (Phase 1 Limited)**
- [ ] Generate public link for project
- [ ] Enable/disable public link
- [ ] Set link expiration
- [ ] Password protect link
- [ ] Viewers can view read-only
- [ ] Viewers can duplicate to their own workspace
- [ ] Viewers can download assets

**Trash**
- [ ] View items in Trash
- [ ] Restore items from Trash
- [ ] 30-day retention period
- [ ] Permanent delete option

**Onboarding**
- [ ] Empty state with "Create your first project" CTA
- [ ] Sample project with example content
- [ ] Onboarding tour
- [ ] Template picker on new project creation
- [ ] "Don't show again" checkbox for template picker

### Nice to Have (P2)

- [ ] Keyboard shortcuts for common actions
- [ ] Bulk tag editing
- [ ] Project templates (save project as template)
- [ ] Quick actions command palette

---

## User Flow

### Happy Path: New User First Project

1. User signs into ComfyUI Cloud
2. Sees empty dashboard with "Create your first project" CTA
3. Clicks CTA, template picker appears
4. Selects a starter template (or blank)
5. Project created, editor opens
6. User sees workflow in Workflows sidebar tab
7. User creates nodes, generates images
8. Generated images auto-save to Generated Media folder
9. User uploads reference images to Assets
10. User creates additional workflow pages
11. User clicks Home button to return to dashboard
12. Project appears in All Projects with thumbnail

### Happy Path: Returning User

1. User signs into ComfyUI Cloud
2. Sees dashboard with existing projects
3. Clicks recent project from Recents sidebar section
4. Editor opens with last-edited workflow active
5. User continues work, changes auto-save

### Alternative Path: Open via Workflow

1. User sees workflow in Recents
2. Clicks workflow directly
3. Parent project opens in editor with that workflow active

### Alternative Path: Organize Existing Work (Migration)

1. Existing user signs in after update
2. Orphan workflows appear in Drafts section
3. User selects workflows in Drafts
4. User moves them to existing or new project

### Error/Edge Paths

**Delete Project**
1. User right-clicks project → Delete
2. Confirmation dialog appears
3. User confirms
4. Project moves to Trash
5. Can restore within 30 days

**Public Link Sharing**
1. User opens project settings
2. Enables public link
3. Optionally sets expiration/password
4. Copies link
5. Recipient opens link
6. Sees read-only view
7. Can duplicate to their own workspace

---

## Design Specifications

### Visual Hierarchy

1. **Dashboard**: Projects are primary focus, sidebar is navigation
2. **Editor**: Canvas is primary focus, sidebar panels support workflow
3. **Project Cards**: Thumbnail is most prominent, name second, metadata tertiary

### Components

| Component | Type | States | Notes |
|-----------|------|--------|-------|
| Sidebar Navigation | New | default, item-active, item-hover | Left sidebar with sections |
| Project Card | New | default, hover, selected, loading | Grid/list item for projects |
| Project Tab | New | active, inactive, hover, close-hover | Figma-style tabs |
| Workflow List Item | New | default, active, hover, drag | Sidebar workflow pages |
| Asset Grid Item | New | default, hover, selected, loading | Thumbnail with actions |
| Folder Tree Item | New | default, expanded, collapsed, hover | Nested folder structure |
| Template Picker Modal | New | open, template-hover, template-selected | Grid of template options |
| Empty State | New | various contexts | CTA-focused empty states |
| Search Bar | Existing/Extend | default, focused, with-results | Global search |
| Context Menu | Existing | open with items | Right-click menus |
| Toggle Button Group | Existing | grid-active, list-active | View switcher |

### Layout & Spacing

**Dashboard**
- Sidebar: Fixed 240px width, always visible
- Content area: Fluid, fills remaining space
- Grid: Responsive columns (auto-fit, min 200px)
- Card spacing: 16px gap
- Content padding: 24px

**Editor**
- Top tabs bar: 48px height
- Sidebar panel: 280px width, always visible
- Canvas: Fills remaining space

### Typography

- Follow existing ComfyUI typography scale
- Project names: Semi-bold, standard text size
- Metadata (dates, counts): Small text, muted color
- Section headers in sidebar: Small caps or uppercase, muted

### Colors

- Follow existing ComfyUI dark theme
- Active/selected states: Primary accent color
- Hover states: Subtle background change
- Starred items: Yellow/gold accent
- Trash items: Muted/dimmed appearance
- Success (save confirmation): Green semantic color
- Destructive actions: Red semantic color

### Animations & Transitions

- Sidebar section expand/collapse: 200ms ease
- Card hover lift: Subtle shadow + scale (100ms)
- Tab switching: Instant (no animation)
- Modal open/close: Fade + scale (150ms)
- Drag and drop: Ghost element follows cursor
- Auto-save indicator: Subtle pulse/fade

### Accessibility

- [ ] Full keyboard navigation (Tab, Enter, Escape, Arrow keys)
- [ ] Focus indicators on all interactive elements
- [ ] Screen reader labels for icons and actions
- [ ] Color contrast meets WCAG AA (4.5:1 minimum)
- [ ] Drag and drop has keyboard alternative
- [ ] Modal focus trapping
- [ ] Skip links for main content areas

### Theme Support

- [ ] Dark mode (primary, matches existing ComfyUI)
- [ ] Light mode (if ComfyUI supports it)

---

## Technical Requirements

### Data Model (Mock Data Structure)

```typescript
interface Workspace {
  id: string;
  name: string;
  projects: Project[];
  drafts: Workflow[];
  trash: (Project | Workflow | Asset)[];
}

interface Project {
  id: string;
  name: string;
  description?: string;
  coverImage?: string;
  tags: string[];
  workflows: Workflow[];
  assets: AssetFolder;
  createdAt: Date;
  updatedAt: Date;
  isStarred: boolean;
  isArchived: boolean;
  publicLink?: PublicLinkSettings;
}

interface Workflow {
  id: string;
  name: string;
  nodes: Node[]; // existing node structure
  createdAt: Date;
  updatedAt: Date;
}

interface AssetFolder {
  id: string;
  name: string;
  items: (Asset | AssetFolder)[];
}

interface Asset {
  id: string;
  name: string;
  type: 'image' | 'video' | 'model' | 'other';
  url: string;
  thumbnail?: string;
  size: number;
  createdAt: Date;
}

interface PublicLinkSettings {
  enabled: boolean;
  url: string;
  expiresAt?: Date;
  password?: string;
  allowDuplicate: boolean;
  allowDownload: boolean;
}
```

### API Requirements

*Note: Phase 1 is frontend prototype only with mock data. API integration is future scope.*

Future endpoints needed:
- `GET/POST/PUT/DELETE /projects`
- `GET/POST/PUT/DELETE /projects/:id/workflows`
- `GET/POST/DELETE /projects/:id/assets`
- `POST /projects/:id/duplicate`
- `POST /projects/:id/share`
- `GET /search?q=`
- `GET /recents`

### Performance

- Dashboard load: < 1 second for up to 100 projects
- Search results: < 300ms response
- Asset thumbnails: Lazy load with placeholders
- Auto-save: Debounced, max 2 second delay
- Editor tab switching: Instant (< 100ms)

### Security

*Phase 1 prototype considerations:*
- Public links should be unguessable (UUID-based)
- Password-protected links require validation
- Future: Authentication required for workspace access
- Future: Authorization checks for project access

---

## Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Feature adoption | 80% of active users create at least 1 project | Analytics: project creation events |
| Projects per user | Average 3+ projects per active user | Analytics: project count per user |
| Workflow organization | 70% of workflows are in projects (not Drafts) | Analytics: workflow location |
| Search usage | 30% of sessions include search | Analytics: search events |
| Public link sharing | 20% of projects have public links created | Analytics: share events |
| User satisfaction | Positive feedback in testing | User interviews, surveys |
| Support tickets | 50% reduction in "where is my work" tickets | Support ticket analysis |

---

## Dependencies & Constraints

### Dependencies

- Existing ComfyUI editor codebase
- ComfyUI design system and components
- PrimeVue component library
- Vue 3 + Pinia state management
- Figma designs (referenced below)

### Constraints

- **Timeline**: Prototype ready for internal testing by tomorrow (2025-11-26)
- **Timeline**: Ship to Discord community by weekend (2025-11-29/30)
- **Scope**: Frontend prototype only, mock data, no backend integration
- **Design**: Must match existing ComfyUI patterns 1:1
- **Platform**: ComfyUI Cloud only (Desktop sync is Phase 2)

### Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Users don't understand new behavior | High | Onboarding tour, sample project, clear empty states |
| Users resist change from current editor-first flow | High | Gradual rollout, user feedback loops, easy migration path via Drafts |
| Prototype doesn't reflect real performance | Medium | Keep mock data realistic in size |
| Timeline too aggressive for quality | Medium | Prioritize P0 features, defer P1/P2 |
| Design inconsistency with existing ComfyUI | Medium | Strict adherence to existing patterns, design review |

---

## Appendix

### Open Questions

- [ ] What specific templates should be included in template picker?
- [ ] Should there be a "quick create" option that skips template picker?
- [ ] How should canvas zoom/position be preserved per workflow?
- [ ] What's the max file size for asset uploads (for mock data)?

### References

- **Figma Designs**: [Library - Asset Management for Teams](https://www.figma.com/design/3jlyGQHIkbdq5M2lyirn0D/%F0%9F%9A%A7-Library---Asset-Management-for-Teams?node-id=50-54047&t=tcPZ4DFCovG22XBC-4)
- **Reference App**: Figma (project/file organization model)
- **ComfyUI Frontend Repo**: (link to be added)
- **ComfyUI Design System**: (link to be added)

### Phase 2 Preview (Team Collaboration)

- Team workspaces
- Invite team members
- Permission levels (viewer, editor, admin)
- Real-time collaboration
- Comments and feedback
- Library Hub for shared assets
- Desktop app sync

### Phase 3 Preview (Organizations)

- Organization hierarchy: Org → Teams → Workspaces
- Admin controls for billing, usage, seats
- SSO/SAML integration
- Audit logs
- Advanced permissions

---

## Approval Checklist

Before coding can begin, ALL items must be checked:

- [ ] Problem statement is clear and validated
- [ ] User personas are defined
- [ ] All user stories have acceptance criteria
- [ ] Functional requirements are complete
- [ ] Design specifications cover all components
- [ ] User flows are documented
- [ ] Technical requirements are feasible
- [ ] Success metrics are measurable
- [ ] Dependencies are identified
- [ ] Stakeholder has reviewed and approved

**Approved by**: _______________
**Date**: _______________
