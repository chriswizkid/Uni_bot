# UNI CLAN BOT

Discord.js v14 bot for UNI. This is a separate project and database from 3ST.

## Run
1. Use Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Add UNI's bot token and a MongoDB connection dedicated to UNI.
4. Set optional role IDs if the feature needs them. Birthday and Poop role IDs have UNI defaults in `index.js`.
5. Run `npm install`, then `npm start`.

## UNI server
- Guild ID: `1546213613423820990`
- Prefix: `-`
- Database name: `uni_bot`
- Bot description: `UNI CLAN BOT\n\n~made by chris_wizkid~`

## Ticket panel setup (exact steps)

The bot supports both a single-button ticket panel and a dropdown ticket panel. Use the dropdown workflow when you want a selectable list like the Discord screenshot.

### Create a dropdown panel
1. Make sure the bot has **Manage Channels**, **View Channels**, **Send Messages**, **Read Message History**, and **Manage Roles** only if you use role-based access features. The person setting it up needs **Manage Server**.
2. Create a Discord **Category** where new ticket channels should appear (for example, `🎟️ Tickets`).
3. In the channel where the public ticket panel should appear, type `-multipleticket`.
4. Click **Set Up First Ticket Type**.
5. Fill in the ticket name, ticket color, embed title, embed color, and description, then submit.
6. Choose which users/roles get **access only** (no ping), and separately choose who gets **access + mention**. You can leave either list empty. There is no mention-only mode.
7. Select the Discord Category created in step 2.
8. Click **Customize Public Button** and set the option label, optional emoji, and color. This label becomes an option in the public dropdown.
9. Click **Configure Questions**:
   - Enter up to **5 questions**.
   - Leave a question field blank to skip it.
   - Leave all 5 blank to create tickets with **no questions**.
   - Each configured question is required when a member opens that ticket type.
10. To add another option to the same dropdown, click **Add Another Ticket Type** and repeat steps 4–9.
11. The public panel is updated automatically. Members select a category from the dropdown. If that category has questions, Discord shows a form before the private ticket channel is created. Their answers are posted inside the new ticket.

**Limits:** One dropdown can contain up to 25 ticket types (Discord's select-menu limit). Each ticket type can ask up to 5 questions (Discord's modal limit).

### Edit an existing ticket type
1. Type `-editticket`.
2. Select the ticket type.
3. Use **Configure Questions** to add, change, or remove questions. Leave all question fields blank to remove the form.
4. Use the other controls to change the ticket details, category, staff access/mentions, or public panel.

### Create a single-button panel
Use `-ticket` instead of `-multipleticket`. It creates one public ticket button. The same question configuration is available after the ticket type is set up.

## Welcome setup
Use `-setwelcome #channel`. The welcome message is:
`Welcome @user to UNI 🪐! You are the {member.count} member!`
The image overlay uses the Fredoka font family and says:
`Welcome @user to UNI 🪐!`

The welcome card uses `assets/uni-welcome-bg.png` at its original brightness. Keep the supplied star-and-cloud image at that exact path.

## Kept
Moderation, configurable dropdown and single-button ticket panels, invite tracking, role tools, welcome/goodbye, utilities, Reaction Set, Kiss, Birthday, Poop and other non-excluded systems.

## Excluded
Level commands, artist, embed, report, Blehhh, level-67/6777, modcheck, rbirthday, ship, webhook, WYR, NHIE, whisper, checkuser and setupreport commands.

## 96 MB hosting note
Ticket dropdowns and question forms use Discord.js components already included in the bot. This update adds no packages, child processes, worker threads, or extra services. It keeps the existing cache limits, MongoDB pool limits, and Sharp memory settings. The bot must still stay within the host's 96 MB process limit; monitor actual memory after deployment.

## Separate credentials
Do not reuse the 3ST token or MongoDB database. Set the UNI token and a separate MongoDB URI in the UNI hosting environment.

Set the Discord application description manually in the Developer Portal to the exact text above; Discord's normal bot API cannot force-edit that application-level field.
