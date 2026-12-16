---
name: class-details
description: Help an instructor or studio fill in what helps students decide on a class - how it feels, what is challenging and the support on offer, who it suits and who it may not, what to expect, the class in steps, its attributes and its music - by asking about the class and drafting answers that are shown before anything is saved. Use when the person wants a better class page, to describe a class in more detail, to fill in "Help students choose", to make a class stand out, or has a class with only a name and a description.
---

# Class details

On Student Body, the class editor's "Help students choose" screen has seven groups: Feel, Challenge and
support, Fit, What to expect, Class flow, Attributes, and Music. Each one that is filled shows on the class
page and helps the right students find the class, and some feed the filters students use (intensity,
atmosphere, music). A class with only a name and a description leaves all seven empty.

Most of this is knowledge only the teacher has: what is hard about the class, who it is not for, how a
session runs. Your job is to ask the right questions, turn the answers into short entries in Student Body's
voice, show exactly what will be saved, and save it once they agree. Never fill a group with something the
person did not tell you.

## Steps

1. **Which class.** `whoami`, then `list_classes` (with `studio` for a studio's classes). If the person names
   no class, offer the ones they care about most, published classes first. Then `get_class`: its
   `helpStudentsChoose` lists the groups that have something and the ones still empty, and the row shows
   what is already written.
2. **Where the words live.** If the class uses a program (`formatId` is set), its texts and six of the
   groups belong to the program, and saving them changes every class that uses it: say so, show which
   classes with `list_programs`, and save with `update_program`. Attributes stay each class's own
   (`update_class` with `format`). If `viewerEditScope` says the person may edit only the class's content,
   leave its practical details alone.
3. **Read the voice.** Read the connector's copy guidelines, its resource "Writing for Student Body",
   before drafting anything.
4. **Ask, in one message.** Skip the groups that are already filled unless the person wants them revised.
   Number the questions by group, keep each one short, and offer the choices where a field has a list:
   - **Feel:** what is the room like (the words of the `atmosphere` field), and how do students feel
     afterward (at most two, the words of `feelingStatesPrimary`)?
   - **Challenge and support:** what is the hardest part, and what help is on offer (options, props, cues)?
   - **Fit:** who is it great for, who might it not suit, and is there a question a student can ask
     themselves to know if they are ready?
   - **What to expect:** how does a session run from start to finish, and which parts of the body does it
     work (the words of `bodyFocus`)?
   - **Class flow:** the class in three to eight steps, a few words each.
   - **Attributes:** which of these are true, in plain words: drop-in friendly, small group, partner work,
     taught to the group together, hands-on adjustments or spoken cues only, self-guided, builds week to week,
     a course of a set number of weeks, community, a workshop, a retreat, music sets the pace, live music,
     candlelit, practiced in silence, a heated room, equipment provided, women only, instructors only.
   - **Music:** what kind of music (the words of `musicTags`; "None / silent" is an answer), a line about
     it in their words, and a playlist link if they have one.

   What the name and description already say can become a suggestion to confirm ("It sounds like it suits
   people new to the reformer: is that right?"), never an answer.
5. **Show the draft.** One table per group, with each field and exactly the text or words that will be
   saved. Write the free text (challenge, support, fit lines, what to expect, the steps, the music line) in
   the class's language, its `contentLanguage`; if that is not set, ask and set it. The tag fields
   (atmosphere, how students feel after, body focus, music) take the English words from each field's list,
   as written: Student Body translates them for students, and a word outside the list is shown untranslated
   and matches no filter. Wait for a yes, and show the draft again if they change anything.
6. **Save.** One `update_class` (or `update_program`) call with every field and `confirmed: true`. The
   answer says which groups are still empty: say which, and offer to go on or stop there. A group with
   nothing true to say can stay empty.
7. **Photos.** The connector handles no photos, and real photos do more for a class page than anything
   else. When the answer says the class, its program or its class-flow steps have no photos, tell the
   person where to add them in the console: the class's photos on the class editor's About screen, a
   program's on the program editor's About screen, and a photo for each step under Help students choose,
   then Class flow. If their own profile has no photo (`get_my_profile` says so), the same: You, then
   Profile, with their photo under Identity and teaching photos under Media Gallery.
8. **Publish, if it is a draft.** Offer `publish_class`: call it without `confirmed` first, so the person
   sees the class as it will appear and anything still missing.

## Rules

- Never invent a fact about the class: the heat of the room, equipment, touch, music, who it is for. Ask.
- "Women only" and "Instructors only" are rules students see beside the booking button. Set one only when
  the person states it as a rule of the class.
- Class flow is captions only. If the tool refuses because the steps already hold photos, the person
  changes the steps in the console, under Help students choose, then Class flow.
- Keep it short: a fit line is one line, up to eight of each; a step is a few words.
- Leave texts that are already written as they are unless the person asks; offer improvements separately.
- This skill does not change price, capacity, booking or schedule. Those are the other skills' and the
  console's.
