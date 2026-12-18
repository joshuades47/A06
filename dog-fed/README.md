# Ranger — an NFC tag that stops double feeding

Stick an NFC tag by the dog food. When anyone taps it with their phone:

- **If this meal hasn't been given yet:** it's logged, and the whole family gets a notification like
  *"Breakfast done — Mom fed Ranger breakfast at 7:12 AM"*.
- **If this meal was already given:** the phone shows a big red **🛑 Already fed!** with who fed him and when. Nothing is sent.
- **Everything resets at 9 PM every day.** Taps from 9 PM until 3 PM count as **breakfast**; 3 PM to 9 PM is **dinner**.
  You can change the dinner hour during setup.
- Tapped by mistake? Press **Undo** and the family is told the dog has *not* been fed.

No account and no app to build. Notifications go through [ntfy](https://ntfy.sh), a free push-notification service.

## Setup (about 10 minutes)

### 1. Put the page online (one time)
In this GitHub repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Pick the
branch with this folder (`main` once merged), folder `/ (root)`, then **Save**. After a minute the page is at:

```
https://joshuades47.github.io/a06/dog-fed/
```

### 2. Create your tag link
Open that address on your phone. Ranger's name is already filled in. It makes a **private family channel** and shows the
link to put on the tag. That link is your "NFC file".

### 3. Write the link to the NFC tag
Any NTAG213/215/216 sticker or card works.
- **Android (Chrome):** press **Write it to a tag now** on the setup page and hold the tag to the back of the phone.
- **iPhone (or Android):** in the free **NFC Tools** app: *Write → Add a record → URL/URI →* paste the link → *Write*,
  then hold the tag near the top of the phone.

### 4. Everyone in the family
1. Install the free **ntfy** app (App Store or Google Play).
2. Tap **+** and subscribe to the channel name shown on the setup page (server `ntfy.sh`).
3. Allow notifications.
4. Tap the tag once. It asks your name the first time only.

iPhones read NFC tags with the screen unlocked, no app needed (iPhone XR and newer). On Android, NFC must be on in Settings.

## Tips
- **Check without logging:** add `&view=1` to the end of the link and save it as a bookmark or home-screen icon.
- **Keep the channel name private.** Anyone who knows it can see and send your alerts. The name is only in the
  tag link, not in this repo.
- ntfy.sh keeps messages for about 12 hours. That covers spotting a double breakfast or a double dinner,
  but it isn't a long-term history.
