<!-- Generated from Student Body's documentation. Do not edit by hand. -->
<!-- The fields the import fills, from the server schemas -->

# Class, venue and series fields

Catalogue version 0.3.0. Every write also takes `confirmed: true`, set only after the person has seen exactly what will be saved.

## Class type keys

`yoga` (Yoga), `pilates` (Pilates), `strength` (Strength), `dance` (Dance), `meditation` (Meditation), `cycling` (Cycling), `barre` (Barre), `movement` (Movement), `sound_healing` (Sound Healing), `racket_sports` (Racket Sports), `other` (Other).

### `create_venue` — Add a venue

| Field | Type | Meaning |
|---|---|---|
| `studio` | string | The studio's handle or id, as `whoami` lists it. |
| `name` (required) | string (≤ 120 chars) |  |
| `address` (required) | string (≤ 300 chars) | Street address as a person would write it; the city goes in `city`. |
| `city` (required) | string (≤ 120 chars) |  |
| `setting` | string: `Indoor`, `Outdoor`, `Virtual` |  |
| `description` | string (≤ 2000 chars) |  |
| `studentNote` | string (≤ 400 chars) |  |
| `howToAccess` | array (≤ 10 items) |  |
| `gettingHere` | array (≤ 10 items) |  |
| `parking` | array (≤ 10 items) |  |
| `accessibilityFeatures` | array (≤ 10 items) |  |
| `unit` | string (≤ 80 chars) |  |
| `website` | string (≤ 500 chars) |  |
| `instagram` | string (≤ 200 chars) |  |

### `create_class_draft` — Create a class as a draft

| Field | Type | Meaning |
|---|---|---|
| `studio` | string | The studio's handle or id, as `whoami` lists it. |
| `defaultInstructorId` | string | Studio-owned classes only (with `studio`): the roster teacher who usually teaches it. |
| `ownerInstructorId` | string | With `studio`: create the class as owned by this roster teacher instead of the studio. |
| `name` (required) | string (≤ 120 chars) |  |
| `classType` | string | The class type key, e.g. yoga, pilates, racket_sports. Use list_classes to see the keys in use. |
| `durationMinutes` | integer |  |
| `shortDescription` | string (≤ 400 chars) | One or two sentences students see on cards. |
| `longDescription` | string (≤ 5000 chars) |  |
| `whatToExpectDescription` | string (≤ 3000 chars) | Help students choose, What to expect: pace, structure and what students will do. |
| `experienceLevel` | string: `BeginnersWelcome`, `AllLevels`, `Intermediate`, `Advanced` |  |
| `energyLevel` | string: `Gentle`, `Moderate`, `High`, `Intense` |  |
| `contentLanguage` | string: `en`, `pt`, `es` | The language the texts are written in. |
| `goodFitIf` | array (≤ 8 items) | Help students choose, Fit: who the class is great for, one line each. |
| `notIdealIf` | array (≤ 8 items) | Help students choose, Fit: who it may not suit, one line each. |
| `whatsChallenging` | string (≤ 2000 chars) | Help students choose, Challenge and support: what is hard about the class. |
| `supportProvided` | string (≤ 2000 chars) | Help students choose, Challenge and support: the help on offer (options, props, cues). |
| `selfAssessment` | string (≤ 2000 chars) | Help students choose, Fit: a question a student can ask themselves to know if they are ready. |
| `bodyFocus` | array (≤ 12 items) | Help students choose, What to expect: the parts of the body the class works. Use these words, in English as written, which the app translates and students filter by: Full body, Core, Upper body, Lower body, Hips, Hamstrings, Shoulders, Back, Glutes, Spine, Chest, Arms, Neck. A word outside the list shows as written, untranslated, and matches no filter. |
| `atmosphere` | array (≤ 12 items) | Help students choose, Feel: the atmosphere of the room. Use these words, in English as written, which the app translates and students filter by: Grounding, Supportive, Lively, Focused, Quiet, Communal, Intimate, Playful, Serious, Mindful, Energetic, Restorative, Welcoming, Challenging, Meditative, Calm, Unhurried, Light, Relaxed, Flowing, Controlled, Determined, Intense, Elegant. A word outside the list shows as written, untranslated, and matches no filter. |
| `feelingStatesPrimary` | array (≤ 2 items) | Help students choose, Feel: how students feel after the class, at most two. Use these words, in English as written, which the app translates and students filter by: Grounded, Energized, Stretched, Calm, Open, Centered, Strong, Refreshed, Mobile, Restored, Clear-headed, Confident. A word outside the list shows as written, untranslated, and matches no filter. |
| `subtypes` | array (≤ 6 items) | The style within the class type, in the teacher's own words (Vinyasa, Reformer, Hatha). |
| `focuses` | array (≤ 12 items) | What the class works on. Use these words, in English as written, which the app translates and students filter by: Strength, Flexibility, Balance, Breath, Mobility, Endurance, Coordination, Core, Posture, Alignment, Mindfulness, Recovery, Toning, Definition, Low impact, Cardio, Control, Stability, Long lines, Relaxation, Stillness. A word outside the list shows as written, untranslated, and matches no filter. |
| `musicStyle` | string (≤ 200 chars) | A short music style, shown on the phone's class page. The editor's Music group counts musicTags, playlistUrl and musicDetails. |
| `musicTags` | array (≤ 12 items) | Help students choose, Music: the music in the class. Use these words, in English as written, which the app translates and students filter by: Ambient, Electronic, Instrumental, Classical, World, Lo-fi, Acoustic, Live, Curated playlist, None / silent. "None / silent" is an answer: some students look for silence. A word outside the list shows as written, untranslated, and matches no filter. |
| `musicDetails` | string (≤ 500 chars) | Help students choose, Music: a line about the music in the teacher's words ("a live gong at the end"). |
| `playlistUrl` | string | Help students choose, Music: a link to the class playlist. |
| `classFlow` | array (≤ 12 items) | Help students choose, Class flow: the class in steps, one caption each, in order ("Arrive and breathe", "Sun salutations"). Replaces the steps; an empty list removes them. Photos for the steps are added in the console, and a class whose steps already hold a photo refuses new steps here. |
| `instructionLanguages` | array (≤ 10 items) | Languages the class is taught in, as names ("Portuguese"). |
| `whatToBring` | array (≤ 12 items) |  |
| `cancellationPolicy` | string (≤ 2000 chars) |  |
| `cancelCutoffHours` | integer |  |
| `defaultLocationId` | string | A venue id from list_my_venues. |
| `defaultLocationTier1` | string: `Indoor`, `Outdoor`, `Virtual` |  |
| `defaultCapacity` | integer |  |
| `minimumCapacity` | integer |  |
| `bookingMethod` | string: `native`, `link`, `contact` | native = booked on Student Body; link = the studio's own booking page; contact = WhatsApp or email. |
| `bookingContact` | string (≤ 500 chars) | The link or contact when bookingMethod is link or contact. |
| `isEvent` | boolean |  |
| `isAppointment` | boolean |  |
| `format` | object | Practical details and the Help students choose Attributes, saved as classFormatAttributes. Set only what the person says is true. |

### `create_series` — Create a recurring series

| Field | Type | Meaning |
|---|---|---|
| `classId` (required) | string |  |
| `studio` | string | The studio's handle or id, as `whoami` lists it. |
| `pattern` (required) | string: `weekly`, `biweekly`, `monthly`, `nth_weekday` | weekly = every week on dayOfWeek; biweekly = every other week; monthly = startDate's day of the month; nth_weekday = the weekOfMonth-th dayOfWeek of every month ("first Saturday", "last Friday"). Dates to skip are added afterwards with skip_series_dates. |
| `dayOfWeek` | string: `Monday`, `Tuesday`, `Wednesday`, `Thursday`, `Friday`, `Saturday`, `Sunday` | The weekday, for one day. For several, daysOfWeek instead. |
| `weekOfMonth` | number: `1`, `2`, `3`, `4`, `-1` | nth_weekday only: 1 to 4, or -1 for the last one of the month. |
| `startTime` (required) | string (pattern `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$`) | HH:mm, 24-hour |
| `endTime` (required) | string (pattern `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$`) | HH:mm, 24-hour |
| `startDate` (required) | string (pattern `^\d{4}-\d{2}-\d{2}$`) | YYYY-MM-DD |
| `endDate` | string (pattern `^\d{4}-\d{2}-\d{2}$`) | Last date; omit for open-ended. |
| `locationId` | string | A venue id; omit to use the class's default venue. |
| `roomId` | string |  |
| `capacityOverride` | integer |  |
| `instructorOverrideId` | string | Studio classes: the teacher for this series, if not the class default. |
| `daysOfWeek` | array: `Monday`, `Tuesday`, `Wednesday`, `Thursday`, `Friday`, `Saturday`, `Sunday` (≤ 7 items) | Several weekdays at once, in place of dayOfWeek (weekly, biweekly or nth_weekday): one series per day, made together; a day that would repeat a series the class runs refuses them all. |

### `create_session` — Add a one-off session

| Field | Type | Meaning |
|---|---|---|
| `classId` (required) | string |  |
| `date` (required) | string (pattern `^\d{4}-\d{2}-\d{2}$`) | YYYY-MM-DD |
| `startTime` (required) | string (pattern `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$`) | HH:mm, 24-hour |
| `endTime` (required) | string (pattern `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$`) | HH:mm, 24-hour |
| `locationId` | string |  |
| `roomId` | string |  |
| `capacity` | integer |  |
| `instructorId` | string |  |
| `sessionNotes` | string (≤ 1000 chars) |  |

### `set_class_display_price` — Set the shown price of a class that books elsewhere

| Field | Type | Meaning |
|---|---|---|
| `classId` (required) | string |  |
| `amount` (required) | number | In euros, e.g. 15 or 12.5. 0 shows the class as free. |
| `currency` | string |  |

### `publish_class` — Publish a class

| Field | Type | Meaning |
|---|---|---|
| `classId` (required) | string |  |
| `name` | string (≤ 120 chars) |  |
| `classType` | string | The class type key, e.g. yoga, pilates, racket_sports. Use list_classes to see the keys in use. |
| `durationMinutes` | integer |  |
| `shortDescription` | string (≤ 400 chars) | One or two sentences students see on cards. |
| `longDescription` | string (≤ 5000 chars) |  |
| `whatToExpectDescription` | string (≤ 3000 chars) | Help students choose, What to expect: pace, structure and what students will do. |
| `experienceLevel` | string: `BeginnersWelcome`, `AllLevels`, `Intermediate`, `Advanced` |  |
| `energyLevel` | string: `Gentle`, `Moderate`, `High`, `Intense` |  |
| `contentLanguage` | string: `en`, `pt`, `es` | The language the texts are written in. |
| `goodFitIf` | array (≤ 8 items) | Help students choose, Fit: who the class is great for, one line each. |
| `notIdealIf` | array (≤ 8 items) | Help students choose, Fit: who it may not suit, one line each. |
| `whatsChallenging` | string (≤ 2000 chars) | Help students choose, Challenge and support: what is hard about the class. |
| `supportProvided` | string (≤ 2000 chars) | Help students choose, Challenge and support: the help on offer (options, props, cues). |
| `selfAssessment` | string (≤ 2000 chars) | Help students choose, Fit: a question a student can ask themselves to know if they are ready. |
| `bodyFocus` | array (≤ 12 items) | Help students choose, What to expect: the parts of the body the class works. Use these words, in English as written, which the app translates and students filter by: Full body, Core, Upper body, Lower body, Hips, Hamstrings, Shoulders, Back, Glutes, Spine, Chest, Arms, Neck. A word outside the list shows as written, untranslated, and matches no filter. |
| `atmosphere` | array (≤ 12 items) | Help students choose, Feel: the atmosphere of the room. Use these words, in English as written, which the app translates and students filter by: Grounding, Supportive, Lively, Focused, Quiet, Communal, Intimate, Playful, Serious, Mindful, Energetic, Restorative, Welcoming, Challenging, Meditative, Calm, Unhurried, Light, Relaxed, Flowing, Controlled, Determined, Intense, Elegant. A word outside the list shows as written, untranslated, and matches no filter. |
| `feelingStatesPrimary` | array (≤ 2 items) | Help students choose, Feel: how students feel after the class, at most two. Use these words, in English as written, which the app translates and students filter by: Grounded, Energized, Stretched, Calm, Open, Centered, Strong, Refreshed, Mobile, Restored, Clear-headed, Confident. A word outside the list shows as written, untranslated, and matches no filter. |
| `subtypes` | array (≤ 6 items) | The style within the class type, in the teacher's own words (Vinyasa, Reformer, Hatha). |
| `focuses` | array (≤ 12 items) | What the class works on. Use these words, in English as written, which the app translates and students filter by: Strength, Flexibility, Balance, Breath, Mobility, Endurance, Coordination, Core, Posture, Alignment, Mindfulness, Recovery, Toning, Definition, Low impact, Cardio, Control, Stability, Long lines, Relaxation, Stillness. A word outside the list shows as written, untranslated, and matches no filter. |
| `musicStyle` | string (≤ 200 chars) | A short music style, shown on the phone's class page. The editor's Music group counts musicTags, playlistUrl and musicDetails. |
| `musicTags` | array (≤ 12 items) | Help students choose, Music: the music in the class. Use these words, in English as written, which the app translates and students filter by: Ambient, Electronic, Instrumental, Classical, World, Lo-fi, Acoustic, Live, Curated playlist, None / silent. "None / silent" is an answer: some students look for silence. A word outside the list shows as written, untranslated, and matches no filter. |
| `musicDetails` | string (≤ 500 chars) | Help students choose, Music: a line about the music in the teacher's words ("a live gong at the end"). |
| `playlistUrl` | string | Help students choose, Music: a link to the class playlist. |
| `classFlow` | array (≤ 12 items) | Help students choose, Class flow: the class in steps, one caption each, in order ("Arrive and breathe", "Sun salutations"). Replaces the steps; an empty list removes them. Photos for the steps are added in the console, and a class whose steps already hold a photo refuses new steps here. |
| `instructionLanguages` | array (≤ 10 items) | Languages the class is taught in, as names ("Portuguese"). |
| `whatToBring` | array (≤ 12 items) |  |
| `cancellationPolicy` | string (≤ 2000 chars) |  |
| `cancelCutoffHours` | integer |  |
| `defaultLocationId` | string | A venue id from list_my_venues. |
| `defaultLocationTier1` | string: `Indoor`, `Outdoor`, `Virtual` |  |
| `defaultCapacity` | integer |  |
| `minimumCapacity` | integer |  |
| `bookingMethod` | string: `native`, `link`, `contact` | native = booked on Student Body; link = the studio's own booking page; contact = WhatsApp or email. |
| `bookingContact` | string (≤ 500 chars) | The link or contact when bookingMethod is link or contact. |
| `isEvent` | boolean |  |
| `isAppointment` | boolean |  |
| `format` | object | Practical details and the Help students choose Attributes, saved as classFormatAttributes. Set only what the person says is true. |
