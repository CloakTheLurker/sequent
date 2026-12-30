<img src="mastodon/src/main/ic_launcher-playstore.png" alt="Sequent Logo" width="200" height="200">

## Sequent, the material you Mastodon client

> Sequent is a fork of [Moshidon](https://github.com/LucasGGamerM/moshidon), itself a fork of [megalodon](https://github.com/sk22/megalodon), with a brown/red default theme and a new stylized S icon.

This branch (`rewrite`) is the active development branch for the fork.

## Features

### Flexible Timelines
Under the Home menu you can see your active account's timeline, your server's local timeline, and your server's federated timeline. You can also pin hashtags, lists, other servers, or make a custom view of just your posts, your bookmarks, or your favourites for quick access. Then sort these timelines to prioritize the ones you visit most often.

### Multiple Accounts & Crossposting
Sign in to multiple accounts in the same app and easily switch between them. Press and hold on the boost or fave button to boost or fave a post to a different account than the one you are currently browsing with.

### Drafts & Scheduled Posts
Write posts and save them, or schedule them to post later. Edit and delete your drafts.

### Alt Text Tag & Reminder
An unobtrusive ALT tag appears on images with alt text. Clicking on the icon makes the alt text appear. By default, Sequent will show a warning to add alt text if your post has any attachments lacking alt text. This is for better accessibility, and it can be disabled in settings. You can also hide from your feed all posts that are lacking in alt text.

### Themes & Customization
Sequent is designed according to Material Design principles, with a brown/red palette enabled by default. Follow your device's light or dark mode settings or change the colour palette — including brown/red, your system's Material You colours, purple, black & white, "pitch black" (battery saving), and more. Customize your experience by moving or renaming the publish button, showing or hiding sensitive media by default, reducing motion, collapsing long posts, adding haptic feedback, or making the fave button a heart &hearts; or a star &starf;.

### Not Just For Mastodon
Supports features available on other types of fediverse servers such as admin announcements, showing pronouns in user names, post translation, emoji reactions, local-only posting, and markdown or HTML in posts.

### Fully Federated Feed & Profiles
See all public posts from servers your server federates with and fetch profiles from a user's local server for accurate, up-to-date information.

## And more...
- quote-posts — links to fediverse posts in other posts will be loaded inline like quote-tweets
- manage pinned posts and bookmarks
- manage lists, filters, and most privacy settings
- display pronouns in timelines, threads, and user listings
- get only specific types of notifications, limit who you get notifications from, or group all notifications into one
- automatically add "re:" to the beginning of replies with content warnings
- ask before boosting or deleting posts
- when replying to a boosted post, automatically mention the person who boosted it
- overlay audio from posts, allowing your existing media to keep playing
- auto-reveal content warnings that match ones you've already opened, or always reveal content warnings and sensitive media
- hide media previews in timelines (save data)
- show post interaction counts in timelines
- allow custom emoji in display names
- enable scrolling text for long display names
- hide interaction buttons
- show post dividers

## Building

Sequent uses Java 17 features, so you need JDK 17 or newer. With the Android SDK installed and `sdk.dir` configured in `local.properties`, build from the project directory with:

```bash
./gradlew assembleDebug
```

For a release build:

```bash
./gradlew assembleRelease
```

The debug APK is written to `mastodon/build/outputs/apk/debug/sequent-debug.apk`. Sequent uses the application ID `org.joinmastodon.android.sequent`, so it can be installed alongside the upstream app.

## License

This project is released under the [GPL-3 License](./LICENSE).

## AI Assistance

Parts of this fork — including the Sequent rename, brown/red default theme, stylized S icon, and documentation updates — were made with assistance from OpenCode using DeepSeek V4.1 Flash.
