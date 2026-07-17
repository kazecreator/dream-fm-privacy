# Dream FM 隐私政策

生效日期：2026-07-17

Dream FM 是一款在用户设备上运行的个性化音乐频道 App。本政策说明 Dream FM 如何处理数据，以及在使用 Apple Music、Spotify 和 Apple 系统语音识别功能时会发生什么。

## 我们不收集的数据

Dream FM 开发者不运营用于接收用户数据的后台服务，也不会收集、出售或用于广告跟踪以下信息：

- 姓名、邮箱、电话或通讯录；
- 精确位置、广告标识符或设备指纹；
- 完整收听历史、兴趣频道、喜欢或移除记录；
- 麦克风原始录音或语音转写内容；
- Apple Music 或 Spotify 密码；
- 分析事件、广告数据或跨 App 跟踪数据。

Dream FM 不包含广告 SDK、第三方分析 SDK 或开发者控制的崩溃上报服务。

## 保存在设备上的数据

为了提供频道、播放连续性和本地偏好学习，Dream FM 会在设备上保存：

- 用户选择或创建的兴趣频道；
- 喜欢、移除、快速跳过和持续收听形成的频道偏好；
- 待播队列、最近播放位置、封面缓存和 Widget 状态；
- 首次使用和手势提示的完成状态；
- Spotify OAuth access token 与 refresh token（仅在用户选择 Spotify 时）。

普通设置和频道数据存储在 App 沙盒或 App Group 容器中。Spotify token 存储在 Apple Keychain 中。删除 App 会移除 App 沙盒与 App Group 中的本地数据；为确保 Spotify token 失效，用户还应在 Spotify 账号的 Apps 设置中移除 Dream FM 的访问权限。

## Apple Music

当用户选择 Apple Music 时，Dream FM 会请求媒体与 Apple Music 权限，并通过 Apple 的 MusicKit 框架检索目录、播放音乐和同步用户主动执行的喜欢操作。相关请求直接由 App 发送至 Apple 服务，Dream FM 开发者不会收到用户的 Apple Account 凭据。

Apple 对这些数据的处理受 Apple 自身的隐私政策和服务条款约束。

## Spotify

当用户选择 Spotify 时，Dream FM 使用 OAuth with PKCE 让用户在 Spotify 的授权页面登录。Dream FM 不接触或保存 Spotify 密码。授权 token 保存在设备 Keychain 中，用于检索歌曲、控制播放和同步用户主动执行的喜欢或移除操作。相关请求直接发送至 Spotify。

Spotify 对账号和服务请求的处理受 Spotify 自身的隐私政策和服务条款约束。测试期间，Spotify 功能可能仅对开发者预先批准的测试账号开放。

## 麦克风与语音识别

只有当用户主动启动梦井语音输入时，Dream FM 才会请求麦克风和语音识别权限。音频被传递给 Apple 的 Speech 框架以生成可编辑文字；Dream FM 不会把原始录音发送给开发者服务器或 AI 模型，也不会在完成或取消后保存原始录音。

根据设备、语言和系统能力，Apple 的语音识别可能在设备上处理，也可能使用 Apple 服务。用户可以拒绝权限并改用文字输入，也可以随时在 iOS“设置”中关闭权限。

## 数据共享与跟踪

Dream FM 不将数据出售给数据经纪商，不使用数据投放广告，也不跨其他公司的 App 或网站跟踪用户。为完成用户主动请求，App 只会与用户选择的 Apple Music、Spotify 或 Apple Speech 服务直接通信。

## 用户选择与删除

用户可以在 App 内：

- 重置某个频道的本地学习数据；
- 删除用户管理的兴趣频道；
- 在 iOS“设置”中关闭 Apple Music、麦克风或语音识别权限；
- 在 Spotify 账号设置中撤销 Dream FM 的访问权限；
- 删除 Dream FM App，以移除 App 沙盒与 App Group 中的本地数据；如使用过 Spotify，还应在 Spotify 账号设置中撤销 Dream FM 的访问权限。

## 儿童隐私

Dream FM 不以儿童为目标用户，也不会有意收集儿童个人信息。

## 政策更新

如果 Dream FM 的数据处理方式发生实质变化，本政策会更新生效日期，并在发布新版本前同步更新 App Store Connect 中的 App Privacy 回答。

## 联系方式

如对本政策或 Dream FM 的数据处理有疑问，请联系：

`kevinzhang.tada@gmail.com`

---

# Dream FM Privacy Policy

Effective date: July 17, 2026

Dream FM is a personalized music-station app that runs on the user's device. The developer does not operate a backend that receives user data and does not sell data, serve ads, perform cross-app tracking, or collect analytics.

Dream FM stores selected interests, station preferences, queue state, artwork cache, playback continuity, onboarding state, and widget state locally in the app sandbox or App Group container. If the user chooses Spotify, OAuth access and refresh tokens are stored in Apple Keychain. The developer never receives the user's Apple Account or Spotify password.

When the user chooses Apple Music, the app communicates directly with Apple through MusicKit to search the catalog, play music, and perform user-requested favorite actions. When the user chooses Spotify, the app communicates directly with Spotify to search, control playback, and perform user-requested library actions. Those services process data under their own privacy policies and terms.

Microphone and speech-recognition permissions are requested only when the user starts voice input. Audio is passed to Apple's Speech framework to create editable text. Dream FM does not send raw recordings to a developer server or AI model and does not retain raw recordings after the voice-input session. Depending on the device, language, and system capabilities, Apple may process speech on device or through Apple services. Text input remains available if permission is declined.

Users can reset local learning for a station, delete user-managed stations, disable permissions in iOS Settings, revoke Dream FM access from Spotify account settings, or delete the app to remove data from the app sandbox and App Group container. To ensure that Spotify tokens are invalidated, users who connected Spotify should also revoke Dream FM in Spotify account settings.

Questions may be sent to `kevinzhang.tada@gmail.com`.
