# Feature Guide

## Client dashboard

- Responsive server cards with clear runtime state and resource summaries
- Favorites and custom server groups synchronized with account preferences
- All Servers and Favorites filters
- Permission-aware quick view and manage-server actions
- Command palette opened with `Ctrl+K`
- Durable notifications with read and clear state
- Mobile bottom navigation and viewport-safe overlays

## Server management

- Restyled console, files, databases, schedules, users, backups, network,
  startup, settings, and activity views
- Custom console image, GIF, or video background with readability controls
- Live, one-hour, and 24-hour resource charts backed by seven-day samples
- File action menus constrained to the viewport
- Explicit loading, retry, pending, and error states for network operations

## Administration

- Unified theme across the legacy administration interface
- Branding and Theme Studio controls without source edits
- Public status and announcement management
- Responsive dialogs, forms, uploads, tabs, tables, and navigation

## Visual system

Rock Theme adapts Soft Aurora, Magic Bento, Fluid Glass, Profile Card,
spotlight, gradient, and motion ideas to the panel. Effects are layered behind
content, constrained to their components, and reduced on touch devices or when
reduced motion is requested.

## Persistence and safety

Preferences, notifications, telemetry, and branding use server-side storage
where appropriate. Optimistic interface changes include retry and reconciliation
behavior so a temporary failed request does not silently become permanent UI
state.
