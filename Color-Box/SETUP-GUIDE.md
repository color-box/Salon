# Color Box — Looking After Your Website

Booking now runs on **Cal.com**, which is free and — unlike Calendly's free
plan — lets you have **as many services as you like** at no cost.

Everything below you can do yourself in a few minutes. You never touch the
design, only small clearly-marked spots in `index.html`.

---

## 1. How booking works

When someone clicks **Book**, a small pop-up asks:

- **"I'm a new client"** → they book a **consultation** first.
- **"I'm a returning client"** → they pick **Colour**, **Keratin Treatment**,
  or **Cut & Blowdry**.

Their choice opens the **Cal.com** booking pop-up right on the page. No payment
is ever taken online.

---

## 2. One-time Cal.com setup (about 10 minutes)

### Step 1 — Create your free account
1. Go to **https://cal.com** and sign up (free).
2. Pick a username — this becomes your link, `cal.com/your-username`.
   *(If you already started one, just use that username.)*
3. Connect your Google/Apple/Outlook calendar if you'd like bookings to show
   there automatically (optional).

> Shortcut: Cal.com can **import from Calendly** in one click
> (Settings → Import). It will pull in your existing event for you.

### Step 2 — Set Thursday & Friday availability
1. Go to **Availability** → open your schedule.
2. Switch **on** only **Thursday** and **Friday** (e.g. 9:00–18:00), everything
   else **off**. Save.

### Step 3 — Create your four services ("event types")
Go to **Event Types → + New** and create one for each. The important part is
the **URL / slug** at the bottom of each event — set it to match the list
below exactly:

| Service | Suggested length | Slug must be |
|---|---|---|
| Consultation | 20 min | `consultation` |
| Colour | 90 min | `colour` |
| Keratin Treatment | 120 min | `keratine-treatment` |
| Cut & Blowdry | 60 min | `cut-blowdry` |

Make sure each one uses your Thursday/Friday availability and has **no
payment** required (it's free and won't charge anyone).

### Step 4 — Tell the website your username
1. Open **`index.html`** in any text editor.
2. Near the bottom, find:

   ```js
   const CAL_USERNAME = "lillamazur";
   const CAL_EVENTS = {
       consultation: "consultation",
       colour:       "colour",
       keratin:      "keratine-treatment",
       cut:          "cut-blowdry"
   };
   ```
3. Change `"lillamazur"` to **your Cal.com username**.
4. If you named any slug differently in Step 3, update it here to match
   (the word on the right). Otherwise leave them as they are.
5. Save. Booking is now live for all four services. 🎉

> Don't want four separate services yet? Create just `consultation` in
> Cal.com and set all four slugs above to `"consultation"` for now — then
> split them out later.

---

## 3. Editing your availability (from your phone)

All from the **Cal.com app** (or website):

- **Booked someone via Instagram or phone?** Add a blocked/busy time so the
  website won't offer that slot to anyone else.
- **Day off / holiday?** Turn the day off under **Availability**.
- **New hours?** Update **Availability** — the website follows automatically.

You'll be notified by email each time someone books.

---

## 4. Changing the photos

The site uses the images in the **`images`** folder. To swap any photo, just
**replace the file with your own, keeping the same file name**:

| Where it shows | File to replace |
|---|---|
| Big hero background | `images/hero_bg.png` |
| About / studio photo | `images/service_keratine.png` |
| Colour service card | `images/service_colour.png` |
| Keratin service card | `images/service_keratine.png` |
| Cut & Blowdry card | `images/service_cut.png` |
| Gallery photos | `images/gallery_colour.png`, `images/gallery_keratine.png`, `images/service_colour.png`, `images/service_cut.png` |

For the best look use clear, well-lit photos — landscape (wide) for the hero
and service cards, portrait (tall) for the about photo. Send me your real
photos and I'll drop them in and crop them nicely.

---

## 5. Your details on the site

Already live:

- **Phone / WhatsApp:** 087 326 0060
- **Instagram:** @colorboxireland
- **Location:** Arklow, Co. Wicklow

If any of these change, tell me and I'll update them.
