## 模組投稿（邀請制）

> 本市場目前採邀請制，只接受維護者主動邀請的作者投稿；未受邀的 PR 會直接關閉。
> 受邀作者的 PR 只能送 `experimental`；維護者審核後才會改 `reviewed`／`official`。
> 模組作者自己 repo 的 PR 由作者自行管理，不在本 PR 處理。

- 模組代碼（value）：
- 版本（author.version）：
- 模組原始碼 repo／tag：
- 是否已跑過 `module:check`（A 或 B）：
- 是否已跑過 `npm run submit -- <模組路徑>`：
- 這次變更的集合（dataCollections）：
- 是否使用掛勾（公告／行事曆）：

## 受邀作者確認

- [ ] 我是維護者主動邀請的投稿作者（未受邀請先開 issue 詢問，不要直接送 PR）。
- [ ] 這個 PR 的 `status` 是 `experimental`（fork PR 不可自行標成 official／reviewed）。
- [ ] 我已在自己的 repo 留下對應的版本 tag 或 commit，可供維護者審核。
- [ ] 我了解 `experimental` 不建議在正式環境安裝；審核通過後才會標為 `reviewed`。

## 維護者審核（由維護者填寫）

- [ ] 已對照 `AGENTS.md`／`docs/投稿與審核流程.md` 的最低限度審核清單。
- [ ] 已確認 `module:check`、版本／changelog、集合宣告與掛勾使用。
- [ ] 已確認簽章公鑰（若標為 `reviewed`）。
- [ ] 已決定是否升級為 `reviewed` 或維持 `experimental`。
