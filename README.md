# Tare — Privacy Policy

**Last updated: 4 December 2026**

Tare is a personal finance app for iPhone. This policy says what
happens to your information, in plain words. Where the answer is "nothing leaves
your device", it says so, because for most of what Tare does that is the truth.

## The short version

- **If you use only Tare's free features, Tare sends nothing to us. Ever.** There
  is no account to create, nothing to log in to, and no server of ours involved.
  No paid feature is available yet, so today that is true for everyone.
- **We do not track you, and Tare collects no analytics.** No advertising
  identifiers, no third-party analytics SDKs, no profiling. What Apple can pass
  to us, if you allow it, is under *What Apple passes to us*.
- **We never sell your information**, and we never share it for advertising.
- **We never see your bank username or password.** Nobody at Tare can, by design.

## What Tare does on your device

Reading receipts, recognising text, categorising a purchase, totalling a month,
detecting a recurring charge and writing advice all run **on your iPhone**. None of it involves a network request.

- **Receipt photographs** are read on the device. The photograph you keep with a
  receipt stays on the device you saved it on: Tare does not upload it, and does not
  sync it to your other devices. Like everything an app keeps on your device, it
  is part of that device's backup if you make one (see *Your device's backup*).
  If you choose a folder for receipt pictures, a copy also goes there (see *A
  folder for your receipt pictures*).
- **Finding receipts in your photo library** is optional and off by default. When
  you turn it on, Tare looks at photos on that device only. It keeps a list of the
  photos that looked like receipts, with what became of each and when, and a
  note of how far through your library it has got. It never keeps anything it
  read from a photo. That list stays on the device: it does not sync, and it is
  left out of the device's backup.
- **After you import a file**, Tare keeps, on that device, the file's total for
  each account beside what Tare held for it over the same days, and how the
  difference is made up, so the account's screen can show it later. It holds
  figures, dates and Tare's own identifiers — no account name, sheet name or
  merchant. It does not sync; like everything an app keeps on your device, it
  is part of that device's backup if you make one. Undoing that import forgets
  it, and Delete all data removes it.
- **Card numbers are cut from the text Tare stores.** In the text Tare reads from
  a receipt, and in the comment column of a file you import, any long run of
  digits that could be a card number is cut to its last four before it is saved.
  That text keeps those four digits whatever the payment method; a transaction's
  own card field keeps them only when it was paid by card or wallet, or the
  method is unknown. The other columns of an imported file, such as the place,
  the sheet's name and the transfer column, are kept as the file has them. This
  is done to text, not to the photograph: the picture Tare keeps shows the
  receipt as it was photographed, so if the paper shows a full card number, so
  does the picture — and so does its copy, if you chose a folder for receipt
  pictures. Tare does not scan text you type yourself, such as a note you write.

## Copies of your ledger on your device

Before a change that reaches all your devices at once and changes many
transactions together — an import, undoing an import, tidying up duplicate
categories, or deleting several transactions together or changing their
category or account — Tare saves a copy of
your whole ledger on that device first. If it cannot save the copy, it does not make the change.

- **What a copy holds:** every transaction, including ones you have deleted,
  every account, category and rule, and the text Tare kept from each receipt —
  the same details as your ledger, with nothing added. It does not hold receipt
  photographs.
- **Where it is kept:** in Tare's own storage on that device, never uploaded and
  never synced. The ten most recent copies are kept and older ones are removed.
- **Your device's backup includes them**, like the rest of Tare's data (see
  *Your device's backup*).
- **Delete all data removes every copy kept on the device you run it on**,
  along with everything else there. Copies are never synced, so copies on your
  other devices stay until you run it on each of them, and copies already in a
  device backup stay in that backup until it is replaced.
- **Export everything**, in Settings, gives you a fresh copy of your whole
  ledger together with the receipt photographs kept on that device, as one file
  you save wherever you choose. Tare sends it nowhere itself. Tare cannot yet
  read a copy back in; that is still to be built.

## A folder for your receipt pictures

This is optional and off until you choose a folder in Settings › Receipt
Pictures. Once you do:

- **Tare saves a copy of each receipt photograph you keep into that folder**,
  in a folder for its month, named by the receipt's date, shop, amount and
  currency — for example `2026-12/2026-12-03 Shell 38.12 USD.jpg`. Copy Existing
  Pictures does the same for photographs already kept on the device.
- **The copy is the picture Tare keeps**: turned upright and saved again, so it
  carries none of the details a camera records, such as where and when the
  photo was taken.
- **Wherever the folder is — iCloud Drive, Google Drive, OneDrive, or another
  place the Files app reaches — that service stores and syncs the copies under
  its own terms.** Tare itself sends nothing anywhere: it saves a file into the
  folder you chose, and the service does the rest. Tare does not encrypt the
  copies end to end; whether they are encrypted is up to that service (iCloud
  Drive is end-to-end encrypted only when Advanced Data Protection is on). Anyone
  who can see that folder can see the pictures and their names.
- **Tare never deletes or renames a file in that folder.** Editing a transaction
  does not rename its picture, and deleting a transaction, Stop Saving or Delete
  all data leaves the copies where they are. They are yours to keep or delete.
- **Tare keeps a list on the device** of which receipts it has copied and the
  names it gave them, so that it does not copy one twice. The list does not sync
  and is left out of the device's backup; Stop Saving and Delete all data clear it.

## Sync through your own iCloud

If you are signed in to iCloud, your ledger syncs between your own devices using
Apple's CloudKit, in **your** private iCloud database. We have no access to it —
it is your Apple account, not ours, and Apple bills the storage to you.

Your personal details in that database are **end-to-end encrypted**, so they are
unreadable even to Apple: merchant names, notes, tags, the last four digits of a
card, transfer counterparties, receipt text and addresses, account names, account
numbers' last digits, institution names, category names and rule values. The rest is encrypted by
Apple but not end-to-end: amounts, currencies, dates, how you paid (card, cash
and so on), the type of each account, category icons, whether a transaction was
typed, scanned or imported, how each rule matches, and the app's own identifiers
and flags. That was our choice, not a limit of CloudKit: without the names beside
them these say little, and if your iCloud Keychain is ever reset you lose the
synced copy of every end-to-end encrypted detail, which should not include your
figures.

## Your device's backup

Tare's data on your iPhone — your ledger, the copies of it described above, and
any receipt photographs — is part
of your phone's backup, exactly as every app's data is, if you back it up to
iCloud or to a computer. Apple encrypts iCloud Backup, but it is
**end-to-end encrypted only if you turn on Advanced Data Protection** for your
Apple account; otherwise Apple holds the keys to it. The end-to-end encryption
described in the section above applies to Tare's sync database, not to your
device's backup. Tare cannot see either.

## What Apple passes to us

If you have chosen, in your device's settings, to share analytics with app
developers, Apple passes us crash reports and aggregated usage figures. If you
test Tare through TestFlight and send feedback, we receive what you send: your
comment, any screenshots, your device model and system version, and any crash
report you choose to send. We use it to fix the app, and copies we download to
do that are deleted afterwards.

## If you connect a bank (a paid feature, not available yet)

**Connecting a bank is not available yet**, and nothing in this section happens
in the app today. It says how it will work, so you can judge it before it
arrives, and this policy will be updated before it does. It will be optional and
part of a paid subscription. Paid features are the only parts of Tare that
involve our servers.

- **You sign in with Apple first.** Connecting a bank needs an account on our
  servers so the connection belongs to you. Tare uses Sign in with Apple and does not ask
  Apple for your name or your email address. We store the identifier Apple gives
  us for Tare. If Apple includes an email address anyway, we keep it too,
  encrypted under a key unique to you. For each device you sign in on, we also
  keep a random identifier Tare makes for that device, the word "iPhone" or
  "Mac" (never your device's own name), and when that sign-in started and when
  it ends. Deleting your account deletes all of this, and disconnects any bank
  first. It does not yet remove Tare from the apps using Sign in with Apple in
  your Apple Account settings; you can remove it there yourself.
- **Your bank credentials never reach us.** The connection is made through
  **Plaid**, whose own screen collects them; they travel from your device to
  Plaid and never through Tare. We receive a token that lets us read
  transactions, and nothing that could let anyone sign in to your bank.
- **We request read access only**: your accounts, their balances and their
  transactions. Not the ability to move money.
- **What we store**: the access token and your bank's name, encrypted under a
  key unique to you; each account's name, type, last four digits and balance;
  and the transactions we read, with their merchant names and notes encrypted
  under your key. Amounts, dates and account names are not encrypted under your
  key. We keep them so they can be matched against receipts you have already
  entered and not counted twice.
- **You will be able to disconnect at any time**, in the app. Disconnecting
  revokes the token with Plaid, so it can no longer be used to read your bank.
  The accounts and transactions already read stay with your account until you
  delete it.
- Plaid has its own privacy policy, at plaid.com/legal.

## Written advice and harder receipts (paid features, not available yet)

Neither exists in the app today; this says how they will work. Written advice
from a language model will send our server a summary of the figures it describes
(amounts, categories, dates) and any question you type about your spending.
Reading a receipt your device could not will send that receipt's text. Our
server will pass these to Anthropic, whose model writes the reply. Your receipt
photographs are never sent. The advice Tare gives today is written on your
device.

## What we keep, and for how long

- Free tier: nothing, because the app sends us nothing.
- Paid tier: what is listed above, until you delete your account. Ending a
  subscription does not delete your account or what we hold; Delete Account, in
  the app, does. It removes everything from our live database at once, after
  disconnecting any bank. Copies in our database backups remain until those
  backups expire.
- Deleting a transaction hides it at once, on every device that syncs your
  ledger, and leaves it out of the CSV export — but it is kept, hidden, on
  your devices and, if you sync, in your iCloud, until you use Delete all
  data. Tare does not yet remove hidden transactions on a timer; if that
  changes, this policy will say so first.
- Delete all data, in Settings, erases your ledger on this device and, if it
  syncs through your iCloud, on your other devices too. Receipt photographs do
  not sync, so it removes every receipt photograph kept on this device —
  whether or not a transaction still names it — and none kept on your other
  devices; run it on each device whose photographs you want removed.
  Deleting the Tare app from an iPhone removes the photographs it kept
  there, but not the copies in a folder you chose for receipt pictures. It also removes the copies of your ledger kept on this device (see
  *Copies of your ledger on your device*) and clears the diagnostics record
  (below) and the import totals kept on this device. A file you saved with
  Export everything or Export as CSV is yours and is not touched, and nor are
  the copies in a folder you chose for receipt pictures.
  Delete all data does not touch an account on our servers.
- Signing out of iCloud on a device, or turning iCloud off for Tare in the
  device's settings, removes Tare's synced copy of your ledger from that
  device, and anything that had not yet reached iCloud goes with it. Export as
  CSV before you do either if you are not sure everything has synced.
- Like any server, ours sees the internet address each request comes from. It
  uses it only to limit how often it can be called, holding it in memory for a
  minute at a time and never writing it down; the
  company that hosts our server may keep it in its own logs. Our own logs note
  when an account is created, signs in or out, or is deleted, by an account
  number, never by name.
- Our servers do not keep an audit log yet; this policy will be updated before
  they do.

## Diagnostics

Tare can keep a record, on your device, of what the app did: when it locked and
unlocked, what was saved, deleted or imported, which messages it showed you, how
it opened your ledger, what iCloud sync reported, and any crash or hang report
that Apple's MetricKit hands the app about itself. It exists so that, when
something goes wrong, you can send us a complete account of it instead of
describing it from memory.

- **It stays on your device.** Tare never sends it anywhere. It leaves the device
  only when you choose *Export Diagnostics* in Settings and share the file
  yourself — by AirDrop, Mail, Messages or whatever the share sheet offers.
  Nothing is sent until you do, and you can look at the file first.
- **It is on by default in TestFlight test builds and off in App Store builds.**
  Settings › Diagnostics has the switch either way.
- **Full detail includes amounts and names.** In *Full* detail the record holds
  the amounts, merchant names, account names and category names involved in
  what you did. In *Redacted* detail it holds their currency, sign and length
  instead. Test builds start in Full detail, because a record of a wrong amount
  with the amount taken out is no use for fixing it; you can change it.
- **What it never holds:** the text of a receipt, a receipt photograph, your
  bank details, your notes, or anything from your photo library beyond the
  photo's own identifier.
- *Clear Diagnostics* deletes the record and the crash reports on that device,
  and so does *Delete all data*.
  The record is not part of your device's backup and is kept to about 16 MB,
  after which the oldest part is discarded.

If you do send us a diagnostics file, we use it to fix the fault it shows and
delete our copy afterwards, as with TestFlight feedback.

## Children

Tare is not directed at children under 13 and we do not knowingly collect their
information.

## Your rights

Wherever you live, you can ask what we hold, ask for a copy, ask for it to be
corrected, or ask for it to be deleted. If you have never signed in to Tare, the answer
to the first question is "nothing", apart from any feedback you chose to send
through TestFlight. Export of your own ledger is built into the
app, as CSV, and needs no request.

## Changes

If this policy changes in a way that affects what happens to your information, the
date at the top changes and the new version is published here before it takes
effect. The app downloads no instructions of its own, so a change in what it sends can
only reach you in an app update.

## Contact

Tareque Rishad — tareque.rishad@gmail.com
