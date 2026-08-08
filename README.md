# Building the .ipa without a Mac

Xcode only runs on macOS — but GitHub gives you a **free macOS build machine**
through GitHub Actions, so you never have to install Xcode yourself. Here's
the whole flow from Windows:

## 1. Push this folder to GitHub
1. Create a free account at github.com if you don't have one.
2. Create a new **public** repository (public repos get free macOS runner
   minutes; private repos get a smaller free quota too, which is enough for
   this).
3. Upload everything in this folder to that repo (drag-and-drop on
   github.com works fine, or `git push` if you use Git).

## 2. Run the build
1. In your repo, go to the **Actions** tab.
2. Click **Build iOS IPA** → **Run workflow**.
3. Wait ~5–10 minutes. When it's green, open the finished run and download
   the **App-unsigned-ipa** artifact (a zip containing `App-unsigned.ipa`).

## 3. Install it on your iPhone 14 Pro Max with 3uTools
1. Plug your iPhone into your Windows PC and open 3uTools.
2. Go to the app install / sideload section (in 3uTools this is usually
   under **Apps** → **Install**, sometimes labeled with a "sign with Apple
   ID" option for non–App Store ipas).
3. Point it at `App-unsigned.ipa` and sign in with your Apple ID when
   prompted — this is what actually signs the app for your device, since
   the ipa itself is unsigned.
4. Install. The "4D Setu" icon will appear on your home screen.

**Known limitation (Apple's, not 3uTools'):** apps signed with a free
personal Apple ID expire after **7 days** and Apple limits you to a handful
of such apps at a time. After it expires, just reinstall the same ipa the
same way — no rebuild needed. A paid Apple Developer account ($99/year)
removes the 7-day limit.

## If you'd rather skip all of this
The PWA version (index.html + manifest + service worker) already installs
as a home-screen icon straight from Safari — full-screen, offline-capable,
no expiry, no signing, no GitHub, no 3uTools. That's the low-effort route;
this Capacitor route is only worth it if you specifically need a "real" app
in 3uTools/your app list rather than a Safari-installed one.
