# CS-360-Inventory-App

CS 360 portfolio: StockTap, an Android inventory app written in Java, with login, a shared inventory grid, and SMS alerts when an item runs out.

Author: M.T

## Files in this repository

- `MT_InventoryApp_Project3.zip`: the full Android Studio project from Project Three (Java, Groovy build files, min SDK 34). It includes the UI from Project Two, which I used as the starting point for the code.
- `MT_StockTap_Inventory_App_Launch_Plan.docx`: the launch plan for publishing the app on Google Play.

To run it, unzip the project, open the `MT_InventoryApp` folder in Android Studio, and let Gradle sync. Android Studio creates its own `local.properties` with your SDK path.

## Reflection

### What were the app's requirements and goals, and what user needs did it address?

The app is for a small warehouse or shop that still tracks stock on a clipboard or a spreadsheet. The requirements were a login screen where users can also create an account, a grid that shows every item with its count, the ability to add, edit and delete items, and a text alert when an item hits zero. Everything is saved in a local SQLite database, so nothing is lost when the app closes. The user needs behind it were simple: staff need to see what is out of stock at a glance, change counts quickly during a shift, and hear about an empty item without having to go check the app.

### What screens and features were needed for a user-centered UI, and why did the designs work?

There are four screens: Login, the inventory grid, the Add/Edit item form, and a Text alerts screen that asks for SMS permission. The grid is the main screen. A summary row at the top shows the number of items, units on hand and how many are out of stock, and empty items are listed first, so the most important question gets answered before anyone scrolls. Each card has big minus and plus buttons, 64dp tall, since warehouse staff may be wearing gloves. Every count change can be undone, so a wrong tap is a two-second fix.

I tried to keep users in mind with smaller things too. Errors show under the field they belong to. Out of stock is written in words as well as shown in red. Icon buttons have content descriptions that name the item for TalkBack, and text uses sp so it scales with the phone's font setting. The app only asks for SMS permission after the first item is saved, and it shows a sample text first so the user knows what they're agreeing to. I think the designs worked because each screen has one clear job and the main action is always easy to find.

### How did you approach coding the app, and how could those strategies help in the future?

I started from the Project Two layouts and built one screen at a time, getting each one working before moving on. I split the code into packages by job: `data` for the database and all the SQL, `model` for plain data classes, `security` for password hashing, `sms` for sending alerts, and `ui` for the activities. The Project One plan had every query in one `DatabaseHelper`. I moved the queries into `UserRepository` and `ItemRepository` and kept the method names from the plan, so the activities call methods like `addItem()` or `updateQuantity()` and never write SQL themselves.

Passwords are stored as salted PBKDF2 hashes, and the hashing runs on a background thread so the login screen doesn't freeze. Splitting code by responsibility, keeping data access out of the UI, and keeping slow work off the main thread are habits I can use in any app, Android or not. They also make it easier to change one part later, like swapping SQLite for a server database, without rewriting the screens.

### How did you test the code, why does it matter, and what did testing show?

I wrote JUnit tests for the two classes that don't depend on Android. The `PasswordHasher` tests check that a correct password verifies, a wrong one is rejected, the stored hash never contains the password, the same password gets a different salt each time, and a damaged stored value is rejected. The `InventorySummary` tests check the totals for an empty inventory and a normal one, and that a negative count is stored as zero. For the rest I ran the app in Android Studio and went through a test list: sign up, log in, add, edit and delete items, and bring a count to zero with SMS permission both allowed and denied.

Testing matters because a lot of bugs only show up on paths you don't try every day. The denied-permission path was the main one for me. Permission can also be turned off later in Settings, which is why the app checks it again right before every text instead of trusting what it saw earlier. The unit tests also gave me a quick way to make sure the password code still worked after I changed other parts of the app.

### Where did you have to innovate to overcome a challenge?

SMS alerts were the hardest part to get right. Android asks for SEND_SMS at runtime, the user can say no, and some devices like tablets can't send texts at all. I didn't want the app to break or keep nagging in any of those cases. The Text alerts screen has a status card that shows whether alerts are on, off, blocked (with a button that opens Settings), or not supported on the device. If alerts are off, the app still works normally, the message after a count hits zero says alerts are off, and a banner on the grid offers to turn them on. I also set the telephony feature to `required="false"` in the manifest so the app still installs on tablets.

### Which component best shows your knowledge, skills and experience?

The inventory grid with its database layer is the part I'm most proud of. It brings together most of what I learned in the course: full create, read, update and delete operations through the repositories, a RecyclerView grid that uses 2 columns on a phone and 3 or 4 on a tablet, a summary row that updates with every change, Undo on count changes, accessibility labels on every button, and the out-of-stock alert when a count reaches zero.

## AI use

I used Claude (Anthropic) to help draft and edit the reflection above. I reviewed and tested the app myself in Android Studio, and I edited the reflection so it matches the work I did.

Anthropic. (2026). *Claude* (Opus 5.5) [Large language model]. https://claude.ai
