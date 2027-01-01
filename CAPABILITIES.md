# HTTP 接口清单 · 0.5.1.dev4

固定合同 220 项；完整实现 13、部分实现 49、未支持 158。保留 159 项目标尚未完成。

本版只做离线检查，文件/图片下载与 WXGF 转换仍属部分实现。原图保持字节摘要校验；企业群、未缓存附件与长期稳定性未经本次实机验收。

## 完整实现 · 13

| 操作 | HTTP | 路径 | 限制 |
| --- | --- | --- | --- |
| `health` | GET | `/health` | Process health; no login claim |
| `getCapabilities` | GET | `/v1/accounts/{a}/capabilities` | Explicit per-operation implementation status |
| `acknowledgeEvents` | POST | `/v1/accounts/{a}/consumers/{consumer}/ack` | Durable monotonic per-consumer cursor in the bridge SQLite store; never marks WeChat messages read |
| `forwardByKey` | GET | `/v1/accounts/{a}/forwards/by-idempotency-key` | Persisted forwarding operation lookup by original idempotency key |
| `getSendByKey` | GET | `/v1/accounts/{a}/sends/by-idempotency-key` | Persisted idempotency-key lookup |
| `getSend` | GET | `/v1/accounts/{a}/sends/{id}` | Persisted send operation |
| `getAccountSettings` | GET | `/v1/accounts/{a}/settings` | Bridge-owned persisted hub auto-download policy; never read from or written to an official WeChat profile |
| `updateAccountSettings` | PATCH | `/v1/accounts/{a}/settings` | Replace bridge-owned hub auto-download policy persisted in private SQLite (0–536870912 bytes); does not change WeChat server-side profile or client settings |
| `uploadSource` | POST | `/v1/accounts/{a}/uploads` | Stream one file into private persistent source storage |
| `releaseUpload` | DELETE | `/v1/accounts/{a}/uploads/{id}` | Idempotent upload release; durable ownership prevents deleting in-use files |
| `listTokens` | GET | `/v1/tokens` | Private persistent SQLite token metadata listing without secrets |
| `issueToken` | POST | `/v1/tokens` | Issue scoped API tokens with CSPRNG secrets, salted HMAC-SHA-256 storage, and strict validation |
| `revokeToken` | DELETE | `/v1/tokens/{id}` | Idempotent persistent token revocation |

## 部分实现 · 49

| 操作 | HTTP | 路径 | 限制 |
| --- | --- | --- | --- |
| `listAccounts` | GET | `/v1/accounts` | One already logged-in official client |
| `getAccount` | GET | `/v1/accounts/{a}` | Current native account identity plus truthful connection, authentication and polling transport fields |
| `cancelAccountOperation` | DELETE | `/v1/accounts/{a}/account-operations/{id}` | Pre-dispatch cancellation for supported bridge operations; in-flight native calls cannot be cancelled |
| `getAccountOperation` | GET | `/v1/accounts/{a}/account-operations/{id}` | Persisted bridge account operations including recalls; sign-in, metadata refresh and relationship mutations unavailable |
| `syncContacts` | POST | `/v1/accounts/{a}/contact-sync` | Asynchronous native contact search persisted to the bridge profile; native search limit 50 |
| `listContacts` | GET | `/v1/accounts/{a}/contacts` | Native contact search persisted in the bridge profile; relationship/privacy flags and WeChat label sync unavailable |
| `lookupContacts` | POST | `/v1/accounts/{a}/contacts/lookup` | Live native username lookup for one or two IDs without saving; native profile fields are limited |
| `getContact` | GET | `/v1/accounts/{a}/contacts/{id}` | Bridge profile or live native username lookup; relationship privacy flags unavailable |
| `refreshContact` | POST | `/v1/accounts/{a}/contacts/{id}/refresh` | Asynchronous native username lookup persisted to the bridge profile |
| `createMessageDownload` | POST | `/v1/accounts/{a}/downloads` | Ephemeral text/ZIP export bundle with optional injected media bytes; default media downloads are reported skipped |
| `previewMessageDownload` | POST | `/v1/accounts/{a}/downloads/preview` | Bridge-rendered message download preview; media bytes require an injected media resolver |
| `cancelMessageDownload` | DELETE | `/v1/accounts/{a}/downloads/{id}` | Release an export bundle's content and mark it cancelled |
| `getMessageDownload` | GET | `/v1/accounts/{a}/downloads/{id}` | Ephemeral export bundle status, progress and resolved items |
| `getMessageDownloadContent` | GET | `/v1/accounts/{a}/downloads/{id}/content` | Stream ready single-file or ZIP export content held in bridge memory |
| `listEvents` | GET | `/v1/accounts/{a}/events` | Durable SQLite message/send/operation events; JSON page and SSE; thread/group update kinds not emitted |
| `streamEvents` | GET | `/v1/accounts/{a}/events/stream` | Durable SQLite event stream with Last-Event-ID resume, heartbeat and explicit gap error |
| `forwardMessages` | POST | `/v1/accounts/{a}/forwards` | Separate forwarding of plain text, client-exported image and file XML plus an optional trailing text note; combine mode remains unsupported |
| `syncGroups` | POST | `/v1/accounts/{a}/group-sync` | Persisted background refresh of the observed group catalog via bounded native group search (max 50 per call); not a complete server sync |
| `listGroups` | GET | `/v1/accounts/{a}/groups` | Persisted group catalog from bounded native group search, with snapshot pagination and search; administrative/announcement/join-approval fields stay null |
| `getGroup` | GET | `/v1/accounts/{a}/groups/{id}` | Native contact lookup projected into NativeGroup; owner/admin/announcement/join-approval/membership fields unavailable and returned as null |
| `getGroupMember` | GET | `/v1/accounts/{a}/groups/{id}/members/{username}` | Lookup in the client-saved member list; absent rows remain unconfirmed |
| `listGroupMembers` | GET | `/v1/accounts/{a}/groups/{room}/members` | Client-saved member list via confirmed native get_group_members; alias/server confirmation unavailable |
| `getJob` | GET | `/v1/accounts/{a}/jobs/{id}` | Alias for persisted file/image-send jobs |
| `cancelJob` | POST | `/v1/accounts/{a}/jobs/{id}/cancel` | Alias for pre-submission file/image-send cancellation |
| `retryJob` | POST | `/v1/accounts/{a}/jobs/{id}/retry` | Alias for retrying a failed persisted send job |
| `retryJobCompletedUpload` | POST | `/v1/accounts/{a}/jobs/{id}/retry-completed-upload` | Alias for retrying while reusing the retained staged upload |
| `getMediaJob` | GET | `/v1/accounts/{a}/media-jobs/{id}` | Persisted native file/image-send jobs; transfer byte progress unavailable |
| `cancelMediaJob` | POST | `/v1/accounts/{a}/media-jobs/{id}/cancel` | Idempotent cancellation before native submission; cannot revoke in-flight sends |
| `retryMediaJob` | POST | `/v1/accounts/{a}/media-jobs/{id}/retry` | Retry failed persisted send job from start while attempts < 3; staged upload must remain available |
| `retryMediaJobCompletedUpload` | POST | `/v1/accounts/{a}/media-jobs/{id}/retry-completed-upload` | Retry failed send job reusing the retained staged upload; no separate WeChat-side upload handle exists |
| `lookupMedia` | POST | `/v1/accounts/{a}/media/lookup` | Message media metadata lookup without downloads |
| `getMediaAsset` | GET | `/v1/accounts/{a}/media/{id}` | Client-exported metadata with verified file/image job projection; other media bytes unavailable |
| `getMediaContent` | GET | `/v1/accounts/{a}/media/{id}/content` | Verified file/image bytes with ETag and single byte ranges; tickets unsupported; full media lifecycle incomplete |
| `searchMessages` | GET | `/v1/accounts/{a}/messages` | Contract query validation and snapshot pagination over bounded native search/list plus cached messages; not a full profile database export |
| `recallMessages` | POST | `/v1/accounts/{a}/messages/recall` | Atomic prevalidation and per-message persisted native recall operations; disabled by default when the client profile lists recall_message as a known live failure |
| `getMessage` | GET | `/v1/accounts/{a}/messages/{id}` | Cached or exact native message read with bridge-saved translation projection; unavailable rich fields stay absent |
| `listMessageMedia` | GET | `/v1/accounts/{a}/messages/{id}/media` | Stored message media metadata with autoDownloadAllowed policy; attachment bytes remain unavailable |
| `startMediaTransfer` | POST | `/v1/accounts/{a}/messages/{id}/media-transfers` | Persistent native file/image transfers; originals require message digest; WXGF preview uses pinned official codec; real-client stability unverified; video unsupported |
| `recallMessage` | POST | `/v1/accounts/{a}/messages/{id}/recall` | Persisted native recall with exact server ID, idempotency, late-result writeback and restart recovery; disabled by default when the client profile lists recall_message as a known live failure |
| `cancelOperation` | DELETE | `/v1/accounts/{a}/operations/{id}` | Only queued send/forwarding operations |
| `getOperation` | GET | `/v1/accounts/{a}/operations/{id}` | This bridge's send and forwarding operations |
| `getAccountSchema` | GET | `/v1/accounts/{a}/schema` | Pinned contract metadata and Linux capabilities |
| `createSend` | POST | `/v1/accounts/{a}/sends` | Text, staged files and JPEG/PNG with optional original metadata verification; no delivery confirmation |
| `cancelSend` | POST | `/v1/accounts/{a}/sends/{id}/cancel` | Only before native dispatch begins |
| `listThreads` | GET | `/v1/accounts/{a}/threads` | Native recent-chat contact search projection, snapshot pagination and local filters; read/fold/mute/pin state unavailable |
| `getThread` | GET | `/v1/accounts/{a}/threads/{id}` | Native contact lookup plus observed messages; read/fold/mute/pin state unavailable |
| `listThreadMessages` | GET | `/v1/accounts/{a}/threads/{thread}/messages` | Bounded native list/search for one chat with query-bound snapshot pagination; media bytes unavailable |
| `shutdownDaemon` | POST | `/v1/daemon/shutdown` | Owner-authenticated idempotent graceful drain with stale-identity protection; requires an injected real shutdown_callback and otherwise reports degraded instead of claiming process exit |
| `getStatus` | GET | `/v1/status` | NativeStatus identity/state overlay persisted per data directory |

## 未支持 · 158

| 操作 | HTTP | 路径 | 限制 |
| --- | --- | --- | --- |
| `createAccount` | POST | `/v1/accounts` | No connected native implementation |
| `removeAccount` | DELETE | `/v1/accounts/{a}` | No connected native implementation |
| `updateAccount` | PATCH | `/v1/accounts/{a}` | No connected native implementation |
| `getAccountOperationQr` | GET | `/v1/accounts/{a}/account-operations/{id}/qr` | No connected native implementation |
| `disconnectAuth` | POST | `/v1/accounts/{a}/auth/disconnect` | No connected native implementation |
| `login` | POST | `/v1/accounts/{a}/auth/login` | No connected native implementation |
| `logoutLocal` | POST | `/v1/accounts/{a}/auth/logout-local` | No connected native implementation |
| `getAvatar` | GET | `/v1/accounts/{a}/avatars/{id}` | No connected native implementation |
| `refreshAvatar` | POST | `/v1/accounts/{a}/avatars/{id}/refresh` | No connected native implementation |
| `getCurrentCall` | GET | `/v1/accounts/{a}/calls/current` | No connected native implementation |
| `openCallControlSocket` | GET | `/v1/accounts/{a}/calls/socket` | No connected native implementation |
| `createCallSocketTicket` | POST | `/v1/accounts/{a}/calls/tickets` | No connected native implementation |
| `openCallMediaSocket` | GET | `/v1/accounts/{a}/calls/{call}/media` | No connected native implementation |
| `connect` | POST | `/v1/accounts/{a}/connect` | No connected native implementation |
| `contactLabels` | GET | `/v1/accounts/{a}/contact-labels` | No connected native implementation |
| `createContactLabel` | POST | `/v1/accounts/{a}/contact-labels` | No connected native implementation |
| `refreshContactLabels` | POST | `/v1/accounts/{a}/contact-labels/refresh` | No connected native implementation |
| `deleteContactLabel` | DELETE | `/v1/accounts/{a}/contact-labels/{id}` | No connected native implementation |
| `renameContactLabel` | PATCH | `/v1/accounts/{a}/contact-labels/{id}` | No connected native implementation |
| `contactMutationByKey` | GET | `/v1/accounts/{a}/contact-mutations/by-idempotency-key` | No connected native implementation |
| `contactRequests` | GET | `/v1/accounts/{a}/contact-requests` | No connected native implementation |
| `sendContactRequest` | POST | `/v1/accounts/{a}/contact-requests` | No connected native implementation |
| `deleteContactRequest` | DELETE | `/v1/accounts/{a}/contact-requests/{id}` | No connected native implementation |
| `contactRequest` | GET | `/v1/accounts/{a}/contact-requests/{id}` | No connected native implementation |
| `acceptContactRequest` | POST | `/v1/accounts/{a}/contact-requests/{id}/accept` | No connected native implementation |
| `removeContact` | DELETE | `/v1/accounts/{a}/contacts/{id}` | No connected native implementation |
| `updateContact` | PATCH | `/v1/accounts/{a}/contacts/{id}` | No connected native implementation |
| `removeContactRemarkImage` | DELETE | `/v1/accounts/{a}/contacts/{id}/remark-image` | No connected native implementation |
| `contactRemarkImage` | GET | `/v1/accounts/{a}/contacts/{id}/remark-image` | No connected native implementation |
| `setContactRemarkImage` | PUT | `/v1/accounts/{a}/contacts/{id}/remark-image` | No connected native implementation |
| `listCustomStickers` | GET | `/v1/accounts/{a}/custom-stickers` | No connected native implementation |
| `addCustomSticker` | POST | `/v1/accounts/{a}/custom-stickers` | No connected native implementation |
| `removeCustomSticker` | DELETE | `/v1/accounts/{a}/custom-stickers/{id}` | No connected native implementation |
| `getCustomSticker` | GET | `/v1/accounts/{a}/custom-stickers/{id}` | No connected native implementation |
| `moveCustomSticker` | PATCH | `/v1/accounts/{a}/custom-stickers/{id}` | No connected native implementation |
| `disconnect` | POST | `/v1/accounts/{a}/disconnect` | No connected native implementation |
| `favoriteTags` | GET | `/v1/accounts/{a}/favorite-tags` | No connected native implementation |
| `deleteFavoriteTag` | DELETE | `/v1/accounts/{a}/favorite-tags/{id}` | No connected native implementation |
| `renameFavoriteTag` | PATCH | `/v1/accounts/{a}/favorite-tags/{id}` | No connected native implementation |
| `favorites` | GET | `/v1/accounts/{a}/favorites` | No connected native implementation |
| `addFavorite` | POST | `/v1/accounts/{a}/favorites` | No connected native implementation |
| `deleteFavorite` | DELETE | `/v1/accounts/{a}/favorites/{id}` | No connected native implementation |
| `favorite` | GET | `/v1/accounts/{a}/favorites/{id}` | No connected native implementation |
| `updateFavoriteTags` | PATCH | `/v1/accounts/{a}/favorites/{id}` | No connected native implementation |
| `getFavoriteArticle` | GET | `/v1/accounts/{a}/favorites/{id}/article` | No connected native implementation |
| `getFavoriteChannelsMedia` | GET | `/v1/accounts/{a}/favorites/{id}/channels/content` | No connected native implementation |
| `listFavoriteItemMedia` | GET | `/v1/accounts/{a}/favorites/{id}/items/{dataId}/media` | No connected native implementation |
| `startFavoriteItemMediaTransfer` | POST | `/v1/accounts/{a}/favorites/{id}/items/{dataId}/media-transfers` | No connected native implementation |
| `setFavoriteNote` | PUT | `/v1/accounts/{a}/favorites/{id}/note` | No connected native implementation |
| `forgetCredentials` | POST | `/v1/accounts/{a}/forget-credentials` | No connected native implementation |
| `createGroup` | POST | `/v1/accounts/{a}/groups` | No connected native implementation |
| `updateGroup` | PATCH | `/v1/accounts/{a}/groups/{id}` | No connected native implementation |
| `removeGroupAdministrator` | DELETE | `/v1/accounts/{a}/groups/{id}/administrators/{username}` | No connected native implementation |
| `addGroupAdministrator` | PUT | `/v1/accounts/{a}/groups/{id}/administrators/{username}` | No connected native implementation |
| `clearGroupAnnouncement` | DELETE | `/v1/accounts/{a}/groups/{id}/announcement` | No connected native implementation |
| `setGroupAnnouncement` | PUT | `/v1/accounts/{a}/groups/{id}/announcement` | No connected native implementation |
| `setGroupJoinApproval` | PUT | `/v1/accounts/{a}/groups/{id}/join-approval` | No connected native implementation |
| `leaveGroup` | POST | `/v1/accounts/{a}/groups/{id}/leave` | No connected native implementation |
| `refreshGroupMembers` | POST | `/v1/accounts/{a}/groups/{id}/members/refresh` | No connected native implementation |
| `setMyGroupName` | PUT | `/v1/accounts/{a}/groups/{id}/my-name` | No connected native implementation |
| `listGroupPins` | GET | `/v1/accounts/{a}/groups/{id}/pins` | No connected native implementation |
| `pinGroupMessage` | POST | `/v1/accounts/{a}/groups/{id}/pins` | No connected native implementation |
| `unpinGroupMessage` | DELETE | `/v1/accounts/{a}/groups/{id}/pins/{pin}` | No connected native implementation |
| `getGroupQrCode` | GET | `/v1/accounts/{a}/groups/{id}/qr-code` | No connected native implementation |
| `refreshGroup` | POST | `/v1/accounts/{a}/groups/{id}/refresh` | No connected native implementation |
| `lookupGroup` | GET | `/v1/accounts/{a}/groups/{room}/lookup` | No connected native implementation |
| `removeGroupMembers` | DELETE | `/v1/accounts/{a}/groups/{room}/members` | No connected native implementation |
| `addGroupMembers` | POST | `/v1/accounts/{a}/groups/{room}/members` | No connected native implementation |
| `logout` | POST | `/v1/accounts/{a}/logout` | No connected native implementation |
| `createMediaTicket` | POST | `/v1/accounts/{a}/media-tickets` | No connected native implementation |
| `repairMediaWriteback` | POST | `/v1/accounts/{a}/media-writeback/repair` | No connected native implementation |
| `messageReminders` | GET | `/v1/accounts/{a}/message-reminders` | No connected native implementation |
| `addMessageReminder` | POST | `/v1/accounts/{a}/message-reminders` | No connected native implementation |
| `removeMessageReminder` | DELETE | `/v1/accounts/{a}/message-reminders/{id}` | No connected native implementation |
| `getMessageArticle` | GET | `/v1/accounts/{a}/messages/{id}/article` | No connected native implementation |
| `getMessageCardAvatar` | GET | `/v1/accounts/{a}/messages/{id}/card-avatar` | No connected native implementation |
| `getMessageImage` | GET | `/v1/accounts/{a}/messages/{id}/image` | No connected native implementation |
| `listChatHistoryItemMedia` | GET | `/v1/accounts/{a}/messages/{id}/items/{item}/media` | No connected native implementation |
| `startChatHistoryItemMediaTransfer` | POST | `/v1/accounts/{a}/messages/{id}/items/{item}/media-transfers` | No connected native implementation |
| `getRedPacket` | GET | `/v1/accounts/{a}/messages/{id}/red-packet` | No connected native implementation |
| `openRedPacket` | POST | `/v1/accounts/{a}/messages/{id}/red-packet/open` | No connected native implementation |
| `transcribeMessage` | POST | `/v1/accounts/{a}/messages/{id}/transcript` | No connected native implementation |
| `acceptTransfer` | POST | `/v1/accounts/{a}/messages/{id}/transfer/accept` | No connected native implementation |
| `refuseTransfer` | POST | `/v1/accounts/{a}/messages/{id}/transfer/refuse` | No connected native implementation |
| `clearMessageTranslation` | DELETE | `/v1/accounts/{a}/messages/{id}/translation` | No connected native implementation |
| `translateMessage` | POST | `/v1/accounts/{a}/messages/{id}/translation` | No connected native implementation |
| `getMiniProgram` | GET | `/v1/accounts/{a}/mini-programs/{app}` | No connected native implementation |
| `getMiniProgramPackage` | GET | `/v1/accounts/{a}/mini-programs/{app}/packages/{version}/{package}` | No connected native implementation |
| `listMomentNotices` | GET | `/v1/accounts/{a}/moment-notices` | No connected native implementation |
| `markMomentNoticesRead` | POST | `/v1/accounts/{a}/moment-notices/read` | No connected native implementation |
| `listMoments` | GET | `/v1/accounts/{a}/moments` | No connected native implementation |
| `postMoment` | POST | `/v1/accounts/{a}/moments` | No connected native implementation |
| `markMomentsRead` | POST | `/v1/accounts/{a}/moments/read` | No connected native implementation |
| `momentsStatus` | GET | `/v1/accounts/{a}/moments/status` | No connected native implementation |
| `deleteMoment` | DELETE | `/v1/accounts/{a}/moments/{id}` | No connected native implementation |
| `getMoment` | GET | `/v1/accounts/{a}/moments/{id}` | No connected native implementation |
| `updateMoment` | PATCH | `/v1/accounts/{a}/moments/{id}` | No connected native implementation |
| `getMomentArticle` | GET | `/v1/accounts/{a}/moments/{id}/article` | No connected native implementation |
| `commentMoment` | POST | `/v1/accounts/{a}/moments/{id}/comments` | No connected native implementation |
| `deleteMomentComment` | DELETE | `/v1/accounts/{a}/moments/{id}/comments/{comment}` | No connected native implementation |
| `unlikeMoment` | DELETE | `/v1/accounts/{a}/moments/{id}/like` | No connected native implementation |
| `likeMoment` | PUT | `/v1/accounts/{a}/moments/{id}/like` | No connected native implementation |
| `getMomentMedia` | GET | `/v1/accounts/{a}/moments/{id}/media/{index}/content` | No connected native implementation |
| `listOfficialAccounts` | GET | `/v1/accounts/{a}/official-accounts` | No connected native implementation |
| `followOfficialAccount` | POST | `/v1/accounts/{a}/official-accounts` | No connected native implementation |
| `officialAccountsFeed` | GET | `/v1/accounts/{a}/official-accounts/feed` | No connected native implementation |
| `searchOfficialAccounts` | POST | `/v1/accounts/{a}/official-accounts/search` | No connected native implementation |
| `unfollowOfficialAccount` | DELETE | `/v1/accounts/{a}/official-accounts/{id}` | No connected native implementation |
| `getOfficialAccount` | GET | `/v1/accounts/{a}/official-accounts/{id}` | No connected native implementation |
| `officialAccountMenu` | GET | `/v1/accounts/{a}/official-accounts/{id}/menu` | No connected native implementation |
| `clickOfficialAccountMenu` | POST | `/v1/accounts/{a}/official-accounts/{id}/menu-clicks` | No connected native implementation |
| `officialAccountNotices` | GET | `/v1/accounts/{a}/official-accounts/{id}/notices` | No connected native implementation |
| `refreshOfficialAccount` | POST | `/v1/accounts/{a}/official-accounts/{id}/refresh` | No connected native implementation |
| `setOfficialAccountStarred` | PUT | `/v1/accounts/{a}/official-accounts/{id}/star` | No connected native implementation |
| `getOperationQr` | GET | `/v1/accounts/{a}/operations/{id}/qr` | No connected native implementation |
| `ownProfile` | GET | `/v1/accounts/{a}/profile` | No connected native implementation |
| `updateOwnProfile` | PATCH | `/v1/accounts/{a}/profile` | No connected native implementation |
| `ownAvatar` | GET | `/v1/accounts/{a}/profile/avatar` | No connected native implementation |
| `updateOwnAvatar` | PUT | `/v1/accounts/{a}/profile/avatar` | No connected native implementation |
| `ownCover` | GET | `/v1/accounts/{a}/profile/cover` | No connected native implementation |
| `updateOwnCover` | PUT | `/v1/accounts/{a}/profile/cover` | No connected native implementation |
| `ownQrCode` | GET | `/v1/accounts/{a}/profile/qr-code` | No connected native implementation |
| `resetOwnQrCode` | POST | `/v1/accounts/{a}/profile/qr-code/reset` | No connected native implementation |
| `clearOwnTextStatus` | DELETE | `/v1/accounts/{a}/profile/status` | No connected native implementation |
| `ownTextStatus` | GET | `/v1/accounts/{a}/profile/status` | No connected native implementation |
| `setOwnTextStatus` | PUT | `/v1/accounts/{a}/profile/status` | No connected native implementation |
| `textStatusIcons` | GET | `/v1/accounts/{a}/profile/status/icons` | No connected native implementation |
| `recoverProjection` | POST | `/v1/accounts/{a}/projection/recover` | No connected native implementation |
| `searchContacts` | POST | `/v1/accounts/{a}/search/contacts` | No connected native implementation |
| `stickerCollections` | GET | `/v1/accounts/{a}/sticker-collections` | No connected native implementation |
| `downloadSticker` | POST | `/v1/accounts/{a}/sticker-downloads` | No connected native implementation |
| `stickerPacks` | GET | `/v1/accounts/{a}/sticker-packs` | No connected native implementation |
| `stickerPack` | GET | `/v1/accounts/{a}/sticker-packs/{id}` | No connected native implementation |
| `removeStickerPack` | DELETE | `/v1/accounts/{a}/sticker-packs/{id}/membership` | No connected native implementation |
| `addStickerPack` | PUT | `/v1/accounts/{a}/sticker-packs/{id}/membership` | No connected native implementation |
| `stickerPackItems` | GET | `/v1/accounts/{a}/sticker-packs/{id}/stickers` | No connected native implementation |
| `stickerPackItem` | GET | `/v1/accounts/{a}/sticker-packs/{id}/stickers/{stickerId}` | No connected native implementation |
| `createStickerPreparation` | POST | `/v1/accounts/{a}/sticker-preparations` | No connected native implementation |
| `getStickerPreparation` | GET | `/v1/accounts/{a}/sticker-preparations/{id}` | No connected native implementation |
| `syncStickers` | POST | `/v1/accounts/{a}/sticker-syncs` | No connected native implementation |
| `getAccountStorage` | GET | `/v1/accounts/{a}/storage` | No connected native implementation |
| `sync` | POST | `/v1/accounts/{a}/sync` | No connected native implementation |
| `setThreadFold` | PUT | `/v1/accounts/{a}/threads/{id}/fold` | Gap: no confirmed native fold/minimized-group write capability; valid requests return 501 without changing state |
| `setThreadNotifications` | PUT | `/v1/accounts/{a}/threads/{id}/notifications` | Gap: no confirmed native chat mute/unmute write capability; valid requests return 501 without changing state |
| `setThreadPin` | PUT | `/v1/accounts/{a}/threads/{id}/pin` | Gap: no confirmed native chat pin/unpin write capability; valid requests return 501 without changing state |
| `setThreadTyping` | PUT | `/v1/accounts/{a}/threads/{id}/typing` | Gap: typing/recording indicators require a confirmed native push frame and typing ticket; not connected |
| `markThreadRead` | POST | `/v1/accounts/{a}/threads/{thread}/read-state` | Gap: no confirmed native read-state mutation/version capability; valid requests return 501 without changing state |
| `markThreadUnread` | PUT | `/v1/accounts/{a}/threads/{thread}/unread-mark` | Gap: no confirmed native unread mark and cross-device notification capability; valid requests return 501 without changing state |
| `pendingTransfers` | GET | `/v1/accounts/{a}/transfers` | No connected native implementation |
| `unsafeMessageRaw` | GET | `/v1/accounts/{a}/unsafe/messages/{id}/raw` | No connected native implementation |
| `unsafeProjectMessage` | POST | `/v1/accounts/{a}/unsafe/projections/messages` | No connected native implementation |
| `unsafeUndoProjection` | DELETE | `/v1/accounts/{a}/unsafe/projections/{id}` | No connected native implementation |
| `unsafePushesList` | GET | `/v1/accounts/{a}/unsafe/pushes` | No connected native implementation |
| `unsafePushesStream` | GET | `/v1/accounts/{a}/unsafe/pushes/stream` | No connected native implementation |
| `unsafePushGet` | GET | `/v1/accounts/{a}/unsafe/pushes/{id}` | No connected native implementation |
| `unsafePushAck` | POST | `/v1/accounts/{a}/unsafe/pushes/{id}/ack` | No connected native implementation |
| `unsafeRpc` | POST | `/v1/accounts/{a}/unsafe/rpc` | No connected native implementation |
| `prepareOfficialProfile` | POST | `/v1/profiles/official` | No connected native implementation |
