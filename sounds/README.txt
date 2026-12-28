CUSTOM SOUNDS
=============
Every sound is an .mp3 in this "sounds" folder, next to index.html. A file that is missing means
silence for that sound (there are no built-in sounds). Add them one at a time.
Volumes: click the gear icon (top right) for master, music/ambience and effects sliders and a mute switch.

MENU AND LOBBY
  menu-ambience.mp3                  loops on the main menu and in the multiplayer lobby. It carries on through
                                     menu clicks and hosting. It starts on your first click or key press,
                                     because browsers block sound before that.
  menu-click.mp3                     any button click on the main menu

BEFORE AND BETWEEN QUESTIONS
  lights-to-centre.mp3               before the very first question
  intermission.mp3                   between questions from $2,000 up (starts after the correct sound)
  intermission-2000.mp3              before the $2,000 question
  intermission-1000000.mp3           before the $1,000,000 question
    Singleplayer: plays for about 4 seconds, then stops as the question appears. If the file is missing
    there is no 4 second wait. Multiplayer: loops until the host reveals the question.
    There are no intermissions before $200 to $1,000 questions.

DURING A QUESTION (loops until you lock in, or until the host reveals the answer)
  ambience-100-1000.mp3              $100 to $1,000. Keeps playing when you lock in and carries on
                                     between questions without restarting.
  ambience-2000.mp3   ambience-4000.mp3    ambience-8000.mp3    ambience-16000.mp3
  ambience-32000.mp3  ambience-64000.mp3   ambience-125000.mp3  ambience-250000.mp3
  ambience-500000.mp3 ambience-1000000.mp3
  fastest-finger-first.mp3           Fastest Finger First question: starts when the first answer choice appears
  hover.mp3                          moving over an answer you can pick
  select.mp3                         choosing an answer
  final-answer.mp3                   locking in, from $2,000 up (stops when the answer is revealed).
                                     $100 to $1,000 have no final-answer sound and reveal instantly.

RESULTS (these stop when the next question starts or the game ends)
  correct-100-1000.mp3               right answer, $100 to $1,000
  correct-1000.mp3                   optional: right answer at $1,000 only (otherwise correct-100-1000 plays)
  correct-2000-500000.mp3            right answer, $2,000 to $500,000
  correct-1000000.mp3                right answer, $1,000,000
  wrong-100-1000.mp3                 wrong answer, $100 to $1,000
  wrong-2000-1000000.mp3             wrong answer, $2,000 to $1,000,000

FASTEST FINGER FIRST AND SPEEDRUN RESULTS (multiplayer)
  fastest-finger-first-reveal.mp3    when the table of contestants is first shown
  fastest-finger-first-time.mp3      when the host shows the time

LIFELINES
  fifty-fifty.mp3
  shuffle.mp3                        (a shuffled question skips the intermission)
  skip.mp3
  audience.mp3                       interrupts the current background sound. The bars rise slowly over
                                     about 4 seconds, so a clip that long fits.

NOTES
- Endless mode picks the ambience and results sounds from each question's difficulty.
- The sound plays with the volume you set in the gear settings.

NETLIFY
1. Put this "sounds" folder inside your site folder, next to index.html and the three dict .bin files.
2. In Netlify open your site, go to Deploys, and drag the WHOLE site folder (with sounds and logo)
   onto the drop box. The web address stays the same.
3. Reload with Shift held to skip the cache.
