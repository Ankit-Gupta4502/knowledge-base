
> “I worked on a web-based chat system where the primary challenge was handling **high-frequency real-time updates** efficiently while keeping UX smooth and state consistent across tabs.

> For chat messages, we used **in-memory Redux caching** as the real-time source of truth. Messages are event-driven via WebSocket, so Redux gave us explicit control over state transitions, optimistic updates, and cross-component sharing, which is harder to model with request-based caching alone.

> On initial load, we fetch only the **last 50 messages** of the active chat via a REST API and hydrate the store. As the user scrolls up, we fetch older messages using **cursor-based pagination**, which avoids duplication or gaps when new messages arrive concurrently.

> Even though we may cache thousands of messages in memory, the message payloads are small, and we use **list virtualization** with `react-virtuoso` so only visible messages are rendered. This keeps DOM and render cost low even when large histories are cached.

> For pagination UX, when older messages are loading, we intentionally **block scroll and show a loader at the top**. This avoids scroll-jump jank during prepend operations. It’s a conscious trade-off favoring visual stability over continuous scrolling for short fetch windows.

> We maintain **separate Redux slices** for the chat sidebar and the active chat view. When a new message arrives, we update both slices, enforcing invariants like never increasing unread count for the currently open chat and always syncing the sidebar’s last-message preview from chat state.

> To support multi-tab scenarios, we implemented **BroadcastChannel** for login and logout coordination. On logout, all tabs clear in-memory chat state and close active connections. These actions are idempotent, so redundant events across tabs are safe.

> For correctness, we rely on in-memory updates during active usage, but after long idle periods, sleep, or reconnect, we trigger a **targeted resync**. We refetch the active chat’s recent window and refresh sidebar metadata to reconcile any missed messages. The backend remains the source of truth; client state is treated as an optimization.

> We intentionally don’t support offline message sending in this version to avoid queuing and ordering complexity. If that were required later, we’d add per-chat queues and incremental resync, but this trade-off kept consistency guarantees simple.

> Overall, the system prioritizes fast local updates, predictable state transitions, and graceful recovery paths while keeping network and render costs under control.”