#### BETA v0.0.1 Update
In this version, the Partners Bot has been opened to the public. Necessary Edits Made.
* Data has been reset.
* Commands Synchronized.
* Bug Improvements in Progress.

### BETA v0.1.2 Update
Since `/` is not available on large servers in this version, they can do it more easily with `p!` and `/` commands.
for help menu with prefix: `p!help`

* Update in progress.
* Bugs of prefixed commands will be detected.
* The operability of the prefixed commands will be tested.
* If it is correct and error-free, we will upload it to our original bot.


## Beta v.0.2.2 Update

#### Changes Made:

- Prefix Set for Large Servers You can use `/` or `p!`. For Help `p!help`
- Fixed command directory path, fixed `ENOENT` error.
- Optimized `partner-find` command for prefixed version.
- Fixed incorrect module imports (set correct paths for `PartnerStatus2`, `partnerCategory` modules).
- Cleaned and optimized code, removed unnecessary code blocks.
- Embed messages have been updated, user experience improvements have been made.

### Fixed Bugs:

- Fixed `TypeError` encountered in `partner-find` command.
- Removed `async` keyword that was incorrectly used in the array in `partner-find` command.
- Fixed `scandir` error message when loading scripts.

#### Add-ons:

- Added new `partner-text` command, allowing editing and display of partner text.
- Added new system for dynamic paging, improved user interface experience.

#### Known Bugs and Future Plans:

- [ ] Multilingual support is missing, will be added soon.
- High traffic performance tests are planned.
- Work continues on new features.
- Partner-find Command Operation will be fixed.

Additional Information: Bugs have been detected in most prefix commands. Please notify us immediately if you find a bug by opening a https://discord.gg/zEjQDkF62w ticket.

## Beta v.0.3.2 Update

#### Changes made:

- Changed `/partner-status toggle` to `/partner-status turn on`
- Cleaned and optimized code, removed unnecessary code blocks.
- Embed messages have been updated, user experience improvements have been made.

#### Plugins:

- Added new system for dynamic pagination, improved UI experience.

#### Known Bugs and Future Plans:

- [ ] Multilingual support is missing, will be added soon.
- High traffic performance tests are planned.
- Work on new features is ongoing.
- Partner-find Command Functioning will be fixed.
- [ ] Partner-ol Command Working Will Be Fixed.

## Beta v.0.1.3 Update

#### Changes to be made:

- Multi-Language System will be added.
- Code cleaning and optimization was done, unnecessary code blocks will be removed.

#### Plugins:

- Optimized for dynamic paging, improved user interface experience.

#### Latest Status:

- Beta Update Postponed. 1 Hour Postponement
- Could Lead to Serious Bugs. Developer Teams are Investigating.
- It gives "Internal Server Error" or "Server Error" error in some commands. Developer Teams are Investigating.
- Commands that are bugged or will severely bug the bot are being examined by Tester (Test) Teams.
- Botlist System will be delayed.


## Beta v.0.2.3 Update

#### Changes Made:

- **Multilingual Support Added:** The bot now supports English and Turkish, with plans to add other languages.
- Updated Commands:** All commands have been updated to include multilingual support. Users can now interact with the bot according to their language preference.
- Dynamic Help Command:** The help command is dynamically updated depending on the user's permissions and language settings.
- Command Processing Optimization:** The command processing mechanism has been optimized, improving performance and scalability.
- Debugging and Optimization:** General code cleanup, removing unnecessary code fragments.

### Fixed Bugs:

- **Fixed Interaction Bugs:** Fixed an issue where users' language preferences were incorrectly processed.
- **Text Input Validation:** Improved text input validation in modal submissions, minimized errors.
### Unfixable Bugs:

- The `/partner-ol` command in **Partner-ol.js** does not currently have language support. Our Developer Teams are investigating.

#### Add-ons:

- **New Commands Added:** New commands have been added to allow users to update bot texts.
- UI Improvements:** UI improvements have been made to enhance the user experience.

### Known Bugs and Future Plans:

- **Multilingual Support to be Expanded:** Limited languages are currently supported, more languages will be supported in future updates.(Optional)
- **Performance Improvements:** Performance tests will be performed in high traffic and necessary optimizations will be applied.
- **New Features to be Added:** Work continues on new features that will increase the functionality of the bot.

## Beta v.0.2.5 Update

### The changes that have been made:

- **Partner-Status Command Updated:** The `partner-status` command has been rearranged so that users can check and change their partnership status.
- **Interaction Management Improved:** Improved event handlers for button interactions have been added, "Unknown interaction" error has been reduced.
- **Multilingual Support Added:** The bot now supports English and Turkish languages, other languages ​​are planned to be added.
- **Commands Updated:** All commands have been updated to include multilingual support. Users can now interact with the bot according to their language preferences.
- **Dynamic Help Command:** The help command is updated dynamically depending on the user's permissions and language settings.
- **Command Processing Optimization:** The command processing mechanism has been optimized, performance and scalability have been increased.
- **Debugging and Optimization:** General code cleaning was done, unnecessary code parts were removed.

### Bugs Fixed:

- **Interaction Errors Fixed:** The problem of incorrect processing of users' language preferences has been resolved.
- **Text Input Validation:** Text input validation in modal submissions has been improved and errors have been minimized.

### Uncorrectable Errors:

- The `/partner-ol` command in **partner-ol.js** is not currently supported. Our Developer Teams Are Being Investigated.

### Additions:

- **New Commands Added:** New commands have been added that allow users to update bot texts.
- **User Interface Improved:** Interface improvements have been made to increase user experience.

### Known Bugs and Future Plans:

- **Multilingual Support Will Be Expanded:** Limited languages ​​are currently supported, more language support will be provided in future updates.
- **Performance Improvements:** Performance tests will be carried out in high traffic and necessary optimizations will be applied.
- **New Features Will Be Added:** Work continues on new features that will increase the functionality of the bot.

## Beta v.0.2.5.1 Update

### The changes that have been made:

- **Command Order Changed:** The order of commands has been rearranged and optimized. This change was intended to make users find commands easier and faster.

### Failures and Errors:

- **Language Support Integration Failed:** Some errors were encountered while adding language support. Language support could not be implemented in `partner-ol.js` and `statistik.js` commands.
- **Command Registration Error:** 'Invalid Form Body' error was received due to the requirement that command names be unique. An attempt was made to resolve this error but was unsuccessful.
- **EmbedBuilder Error:** EmbedBuilder related errors could not be resolved. It gives an error when a field name or value is missing in the `EmbedBuilder.addFields` function.
- **MaxListenersExceededWarning Error:** EventEmitter memory leak warning was received while running the bot. This error could not be resolved.

### Known Bugs and Future Plans:

- **Performance Improvements:** Performance tests will be carried out in high traffic and necessary optimizations will be applied.
- **Language Support Will Be Expanded:** Limited languages ​​are currently supported, more language support will be provided in future updates.
- **New Features Will Be Added:** Work continues on new features that will increase the functionality of the bot.

Due to errors encountered in this version, some features could not be activated and errors are being tried to be fixed. Thank you for your support and understanding.

## Beta v.0.2.6 Update

### Changes Made:

- **Increased Maximum Listeners:** Increased the maximum number of listeners to 20 to prevent `MaxListenersExceededWarning`.
- **Improved Error Handling:** Enhanced error handling for guild information fetching:
  - Now logs errors only if the error code is not `10004` (Unknown Guild).
  - Ensures the bot continues to function even if some guilds cannot be fetched.

### Bugs Fixed:

- **Selection Menu Updated:** Replaced deprecated `isSelectMenu()` with `isStringSelectMenu()`.
- **Interaction Errors Resolved:** Fixed `InteractionAlreadyReplied` error:
  - Added checks to ensure `interaction.reply` or `interaction.followUp` is called only once per interaction.
  - Implemented proper error handling to ensure interactions are not acknowledged multiple times.

### Additions:

- **Error Logging Added:** Added comprehensive error logging to identify issues with guild fetching.
- **Text Adjustments:** Minor text adjustments and translation improvements for better clarity.

### Known Issues and Future Plans:

- **Performance Improvements:** High traffic performance tests will be conducted and necessary optimizations applied.
- **New Features:** New features to enhance bot functionality are in development.

In this release, some features could not be activated due to encountered issues, and efforts are being made to resolve these bugs. Thank you for your support and understanding.