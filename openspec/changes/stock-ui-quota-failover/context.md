## Compatibility checks

The live candidate must keep the same Windows Desktop login and Android Remote pairing. Before enabling pooled usage, verify with an isolated Windows client fixture that the current build sends an authenticated usage request to the loopback relay. Confirm that enrollment and refresh still use the original identity and signed challenges. Verify an existing paired Android client can open its expected projects and submit a fresh and an existing chat while the signed-in account is exhausted and the other account is eligible.

The relay prototype only established macOS compatibility. Mixed-plan model-specific quota cannot use ordinary subscription capacity weights. Missing or incomparable model quota evidence must remain unavailable. For cross-workspace replay, the operator must authorize both accounts to receive the same conversation content. Both switches default off.

## Integration notes

The relay came from Soju06/codex-lb PR #2286 (JustYannicc). Retained-context recovery came from AmeenP/codex-lb P06–P08 with the reconnect and same-owner proof prerequisites P01 and P03. The relay uses `CODEX_LB_DESKTOP_RELAY_MODE`; recovery uses `CODEX_LB_QUOTA_FAILOVER_RETAINED_CONTEXT_ENABLED`. Native direct WebSocket turns do not exercise the HTTP Responses bridge recovery. Verify that path on a disposable client configuration before considering any transport change to the daily configuration.

The installed Windows package 26.1201.5006.0 references CODEX_API_BASE_URL in its desktop bootstrap and keeps a separate app-server ChatGPT base URL. This static inspection establishes an override exists, but does not establish that the current authenticated quota poll reaches the relay. The inherited relay projects the GET usage snapshot only. If the Windows build uses live quota updates to reapply the lock, capture the current usage transport and schema before extending the relay.
