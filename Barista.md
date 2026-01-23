# Barista Chat – how it works

Barista is an in-app chat that helps users refine searches and understand Impresso features.

## Components and flow
- BaristaButton (opens the chat): toggles the modal, passes current filters, and emits `filtersChanged` when new filters are applied. See [src/components/barista/BaristaButton.vue](src/components/barista/BaristaButton.vue).
- BaristaModal (container): wraps the legacy `BModal`, hosts the chat on the left and, when `sendCurrentFilters` is on, shows shared filters on the right. It emits `applyFilters` when the user applies Barista’s suggestions. See [src/components/barista/BaristaModal.vue](src/components/barista/BaristaModal.vue).
- BaristaChat (orchestrator): converts store messages to panel format, sends user prompts to the `barista` service, watches `baristaStore.latestMessage`, and emits `suggestFilters` when Barista returns structured filter suggestions. See [src/components/barista/BaristaChat.vue](src/components/barista/BaristaChat.vue).
- BaristaChatPanel (UI): renders the history, tool calls, and reasoning; collects the user prompt; and optionally appends the current search filters to the prompt when `baristaStore.sendCurrentFilters` is true. See [src/components/barista/BaristaChatPanel.vue](src/components/barista/BaristaChatPanel.vue).

## Filter handling
- Incoming filters are simplified in BaristaChat to supported search filters (excluding `hasTextContents`) before being sent to the service.
- Barista’s structured responses may include `search_query.filters`; BaristaChat emits these via `suggestFilters`, and BaristaModal surfaces them for approval.
- `baristaStore.sendCurrentFilters` controls whether the user’s current filters are sent with each message and whether the side panel shows shared filters.

## Data sources
- Service: `baristaService.create({ message })` sends prompts to the backend; socket updates flow into `baristaStore.latestMessage`.
- Store: `useBaristaStore()` keeps `messages`, `latestMessage`, `isWorking`, and the `sendCurrentFilters` flag.

## Integration example
- In search UI, the autocomplete bar wraps Barista with auth gating and receives updated filters:
  - `filters` → passed into BaristaButton → BaristaModal → BaristaChat.
  - `filtersChanged` → emitted by BaristaButton when Apply Filters is clicked in the modal.

## Developer notes
- Reset chat: BaristaModal’s “new chat” button calls `baristaStore.clearMessages()`.
- Height syncing: BaristaChatPanel emits `updateHeight` so the modal can keep the scroll position in view.
- Keep additions ASCII-only and prefer the existing components (Button, Modal, Chat, ChatPanel) before introducing new ones.