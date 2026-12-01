# UNI CLAN BOT

Discord.js v14 bot for UNI. This is a separate project and database from 3ST.

## Run
1. Use Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Add UNI's bot token and a MongoDB connection dedicated to UNI.
4. Set role IDs that UNI actually uses (staff and birthday are required for those features).
5. Run `npm install`, then `npm start`.

## UNI server
- Guild ID: `1546213613423820990`
- Prefix: `-`
- Database name: `uni_bot`
- Bot description: `UNI CLAN BOT\n\n~made by chris_wizkid~`

## Welcome setup
Use `-setwelcome #channel`. The welcome message is:
`Welcome @user to UNI 🪐! You are the {member.count} member!`
The image overlay uses the Fredoka font family and says:
`Welcome @user to UNI 🪐!`

The welcome card uses `assets/uni-welcome-bg.png` at its original brightness. Keep the supplied star-and-cloud image at that exact path.

## Kept
Moderation, tickets and ticket panel editor, invite tracking, role tools, welcome/goodbye, utilities, Reaction Set, Kiss, Birthday and other non-excluded systems.

## Excluded
Level commands, artist, embed, report, Blehhh, Poop, level-67/6777, modcheck, rbirthday, ship, webhook, WYR, NHIE, whisper, checkuser and setupreport commands.

## Separate credentials
Do not reuse the 3ST token or MongoDB database. Set the UNI token and a separate MongoDB URI in the UNI hosting environment.

Set the Discord application description manually in the Developer Portal to the exact text above; Discord's normal bot API cannot force-edit that application-level field.
