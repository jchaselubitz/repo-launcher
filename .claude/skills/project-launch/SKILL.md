---
name: project-launch
description: Provides step-by-step instructions for setting up a new React Native project from this template, including dependency installation, version compatibility checks, configuration verification, database setup, and troubleshooting common setup issues.
allowed-tools: Read, Edit, Write, Grep, Glob
---

## Overview

This skill provides step-by-step instructions for agents to set up a new React
Native project from this template. Follow this workflow when a user wants to
create a new project or clone this template for their own use.

## When to Use

Use this skill when:

- Setting up a new project from this template
- Initializing a project after cloning the template repository
- Verifying that all dependencies and configurations are correct
- Troubleshooting initial setup issues

## Pre-Setup Checklist

Before starting, ensure:

1. **Node.js** (v18 or later) is installed
2. **Yarn** package manager is installed (NOT npm - this project uses Yarn)
3. **Expo CLI** is available (installed globally or via npx)

## Setup Workflow

### Step 1: Version Compatibility Check

**CRITICAL**: Always verify that React Native and Expo SDK versions are
compatible.

1. Check `package.json` for:
   - Expo SDK version (should be 54 as per template)
   - React Native version compatibility
   - React version compatibility

2. Verify compatibility using:
   - Expo's compatibility matrix: https://docs.expo.dev/versions/
   - React Native compatibility: Check that the React Native version matches the
     Expo SDK requirements

3. If versions don't match:
   - Update `package.json` dependencies to compatible versions
   - Check for breaking changes in Expo/React Native release notes
   - Verify all dependencies are compatible with the chosen Expo SDK version

### Step 2: Install Dependencies

1. **Install project dependencies:**
   - Update to the latest version of yarn if needed.

   ```bash
   yarn install
   ```

2. **Verify installation:**
   - Check for any installation errors
   - Ensure all packages from `package.json` are installed
   - Verify native dependencies (WatermelonDB, etc.) are properly linked

### Step 3: Verify Project Structure

Ensure the following directories exist (create if missing):

- `app/` - Expo Router routes
- `features/` - Feature modules
- `database/` - WatermelonDB schema and models
- `lib/` - Gemini client and AI functions
- `components/` - Shared UI components
- `contexts/` - React contexts
- `hooks/` - Custom hooks
- `types/` - TypeScript type definitions
- `constants/` - App constants
- `.claude/skills/` - Claude skills

### Step 4: Environment Variables

1. Check if `.env` or `.env.local` file exists
2. If using Gemini API, create `.env` with:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
3. For other services (if needed), add appropriate environment variables
4. Ensure `.gitignore` includes `.env` to prevent committing secrets

### Step 5: Configuration Files Verification

Verify these configuration files exist and are properly configured:

1. **`babel.config.js`**:
   - Should include `babel-preset-expo`
   - Should have decorators plugin for WatermelonDB
   - Should include `react-native-reanimated/plugin` (must be last)

2. **`tsconfig.json`**:
   - TypeScript configuration should be compatible with React Native and Expo

3. **`eslint.config.mjs`**:
   - ESLint configuration for TypeScript and React

4. **`.prettierrc.json`**:
   - Prettier configuration matching project style rules

5. **`.mcp.json`**:
   - MCP server configuration (DeepWiki, Supabase Local, etc.)

### Step 6: Database Setup

If the project requires a database, follow these steps:

1. **WatermelonDB Schema:**
   - Verify `database/schema.ts` exists
   - Check `database/models/` for model files
   - Review migration files in `database/migrations/` if they exist

2. **Initial Database:**
   - Database will be created automatically on first run
   - Ensure migrations are in order (if any exist)

### Step 8: Initial Build Test

1. **Start Expo development server:**
   ```bash
   yarn start:expo
   ```

2. **Verify server starts:**
   - Check for compilation errors
   - Ensure Metro bundler starts successfully
   - Note any warnings (address critical ones)

3. **Test on platform:**
   ```bash
   # iOS (macOS only)
   yarn ios

   # Android
   yarn android

   # Web
   yarn web
   ```

### Step 8: Code Quality Setup

1. **Run linter:**
   ```bash
   yarn lint
   ```
   - Fix any critical linting errors
   - Note any warnings for later cleanup

2. **Format code:**
   ```bash
   yarn format
   ```

3. **Verify formatting:**
   ```bash
   yarn format:check
   ```

### Step 9: Project Customization

1. **Update project metadata:**
   - Update `app.json` (if it exists) with new project name, bundle ID, etc.
   - Update `app.config.ts` with new project name, bundle ID, etc.
   - Update `package.json` with new project name and description
   - Update `README.md` with project-specific information

2. **Update MCP configuration (if needed):**
   - Modify `.mcp.json` if different MCP servers are required
   - Configure Supabase connection if using local Supabase instance

3. **Review and customize:**
   - Review `.claude/skills/` for project-specific skills
   - Customize features in `features/` directory
   - Update constants in `constants/` directory

## Common Issues and Solutions

### Issue: Version Mismatch Errors

**Symptom**: Errors about React Native or Expo version incompatibility

**Solution**:

1. Check `package.json` for exact version numbers
2. Verify compatibility with Expo SDK version
3. Update dependencies to match compatible versions
4. Clear caches: `yarn new` (runs `expo start -c`)

### Issue: Native Module Linking Problems

**Symptom**: Errors about WatermelonDB or other native modules not found

**Solution**:

1. Clear build caches: `yarn new`
2. For iOS: `yarn clean:ios` then rebuild
3. Reinstall dependencies: Delete `node_modules` and `yarn.lock`, then
   `yarn install`
4. For Expo managed workflow, ensure all packages are compatible

### Issue: TypeScript Errors

**Symptom**: Type errors during compilation

**Solution**:

1. Verify `tsconfig.json` is properly configured
2. Check that `@types/react` and `@types/react-native` are installed
3. Ensure all imports use correct paths
4. Check that types in `types/` directory are properly exported

### Issue: Metro Bundler Cache Issues

**Symptom**: Stale code or unexpected behavior

**Solution**:

1. Clear Metro cache: `yarn new` or `npx expo start -c`
2. Clear watchman: `watchman watch-del-all` (if watchman is installed)
3. Reset cache and restart: `yarn new`

### Issue: Missing Environment Variables

**Symptom**: API errors or missing configuration

**Solution**:

1. Create `.env` file in project root
2. Add required environment variables (e.g., `GEMINI_API_KEY`)
3. Ensure `.gitignore` includes `.env`
4. Restart development server after adding variables

## Post-Setup Verification

After completing setup, verify:

1. ✅ All dependencies installed without errors
2. ✅ Version compatibility verified (React Native ↔ Expo SDK)
3. ✅ Development server starts successfully (`yarn start:expo`)
4. ✅ App runs on at least one platform (iOS/Android/Web)
5. ✅ No critical linting errors
6. ✅ TypeScript compilation succeeds
7. ✅ Environment variables configured (if needed)
8. ✅ Project structure is correct
9. ✅ Database models are accessible (if applicable)

## Next Steps

After successful setup:

1. Review project documentation in `CLAUDE.md`
2. Familiarize with available skills in `.claude/skills/`
3. Check Expo Router patterns in `.claude/skills/expo-router/SKILL.md`
4. Review WatermelonDB model patterns in
   `.claude/skills/watermelondb-model/SKILL.md`
5. Understand Zod V4 patterns in `.claude/skills/zod-v4-patterns/SKILL.md`
6. Begin customizing for specific project needs

## Quick Reference Commands

```bash
# Installation and setup
yarn install              # Install dependencies
yarn start:expo          # Start Expo development server

# Platform-specific
yarn ios                 # Run on iOS
yarn android             # Run on Android
yarn web                 # Run on web

# Code quality
yarn lint                # Run linter
yarn fix                 # Fix linting errors
yarn format              # Format code
yarn format:check        # Check formatting

# Maintenance
yarn new                 # Clear caches and restart (expo start -c)
yarn clean:ios           # Clean iOS build
```

## Notes

- **Always use Yarn**, not npm - the project is configured for Yarn
- **Version compatibility is critical** - React Native and Expo SDK must match
- **Decorators are enabled** in Babel config for WatermelonDB models
- **Native tabs** use `expo-router/unstable-native-tabs` (not standard tabs)
- **Type safety** is enforced - all code should be properly typed
- **Zod V4** is used for all validation - follow patterns in zod-v4-patterns
  skill
