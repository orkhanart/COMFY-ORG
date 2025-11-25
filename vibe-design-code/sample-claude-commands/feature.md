# Feature Implementation Command

You are implementing a new feature for the ComfyUI frontend.

## Context
- This is a Vue 3 + TypeScript project
- Use Composition API with `<script setup>`
- Follow existing patterns in the codebase
- NO `any` types allowed

## Process

### 1. Understand the Feature
First, clarify the requirements:
- What is the feature?
- What components are affected?
- What stores need updates?
- Are there existing similar features to reference?

### 2. Explore Existing Code
Read relevant files before writing:
- Check existing components for patterns
- Check stores for state management patterns
- Check composables for reusable logic

### 3. Plan the Implementation
Create a step-by-step plan:
1. List files to create/modify
2. Describe changes for each file
3. Identify potential edge cases
4. Note testing requirements

### 4. Implement Incrementally
For each step:
1. Make the change
2. Run `pnpm typecheck`
3. Run `pnpm lint`
4. Verify no regressions

### 5. Add Tests
- Add unit tests for new logic
- Add E2E tests for user flows
- Run `pnpm test:unit` to verify

## Quality Checklist
Before completing:
- [ ] No `any` types
- [ ] TypeScript compiles without errors
- [ ] ESLint passes
- [ ] Tests pass
- [ ] Code follows existing patterns
- [ ] No hardcoded values
- [ ] Error handling present

## Feature: $ARGUMENTS
