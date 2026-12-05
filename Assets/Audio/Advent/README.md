# An Advent Calendar — audio files

This folder feeds the 24 doors on `/merry-carlos` (and its preview at
`/merry-carlos-test`). Drop each recording in here as an **MP3**, named
with a two-digit day number:

```
01.mp3   02.mp3   03.mp3   ...   24.mp3
```

The page requests `Assets/Audio/Advent/{day}.mp3` when a door is opened.
If a file is missing, that door just shows "recording still being set
down" instead of breaking — so it's fine to add these gradually as you
record them.

**Extra tracks on a day** (e.g. a bonus message) go in the same folder
under any other filename — day 5 uses `05b.mp3` for its "Bonus Message"
track — and get wired up via the `extras` field on that day's entry in
the `DOORS` array in both HTML files, e.g.:

```js
{ quote: ..., source: ..., extras: [{ label: "Bonus Message", file: "05b.mp3" }] }
```

Each day's recording pairs with the quote already set in the page
(`ye-olde-advente-calendar.html`, the `DOORS` array). For planning,
here's the day → quote → source list as it currently stands:

| Day | File     | Quote                                                                                                                      | Source                              |
|-----|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| 1   | 01.mp3   | If music be the food of love, play on.                                                                                     | Twelfth Night, Act 1, Scene 1        |
| 2   | 02.mp3   | The course of true love never did run smooth.                                                                              | A Midsummer Night's Dream, 1.1       |
| 3   | 03.mp3   | Love looks not with the eyes, but with the mind, and therefore is winged Cupid painted blind.                              | A Midsummer Night's Dream, 1.1       |
| 4   | 04.mp3   | Love is a smoke made with the fume of sighs.                                                                               | Romeo and Juliet, 1.1                |
| 5   | 05.mp3   | But soft, what light through yonder window breaks? It is the east, and Juliet is the sun.                                 | Romeo and Juliet, 2.2                |
| 6   | 06.mp3   | O, swear not by the moon, the inconstant moon, that monthly changes in her circled orb.                                    | Romeo and Juliet, 2.2                |
| 7   | 07.mp3   | My bounty is as boundless as the sea, my love as deep.                                                                     | Romeo and Juliet, 2.2                |
| 8   | 08.mp3   | Shall I compare thee to a summer's day? Thou art more lovely and more temperate.                                           | Sonnet 18                            |
| 9   | 09.mp3   | My mistress' eyes are nothing like the sun.                                                                                | Sonnet 130                           |
| 10  | 10.mp3   | My love is as a fever, longing still for that which longer nurseth the disease.                                            | Sonnet 147                           |
| 11  | 11.mp3   | When my love swears that she is made of truth, I do believe her, though I know she lies.                                   | Sonnet 138                           |
| 12  | 12.mp3   | Being your slave, what should I do but tend upon the hours and times of your desire?                                       | Sonnet 57                            |
| 13  | 13.mp3   | Love is a spirit all compact of fire.                                                                                      | Venus and Adonis                     |
| 14  | 14.mp3   | Love comforteth like sunshine after rain.                                                                                  | Venus and Adonis                     |
| 15  | 15.mp3   | The lunatic, the lover, and the poet are of imagination all compact.                                                       | A Midsummer Night's Dream, 5.1       |
| 16  | 16.mp3   | O, she doth teach the torches to burn bright.                                                                              | Romeo and Juliet, 1.5                |
| 17  | 17.mp3   | She is a woman, therefore may be wooed; she is a woman, therefore may be won.                                              | Titus Andronicus, 2.1                |
| 18  | 18.mp3   | There's beggary in the love that can be reckoned.                                                                          | Antony and Cleopatra, 1.1            |
| 19  | 19.mp3   | Age cannot wither her, nor custom stale her infinite variety.                                                              | Antony and Cleopatra, 2.2            |
| 20  | 20.mp3   | Lovers can see to do their amorous rites by their own beauties.                                                            | Romeo and Juliet, 3.2                |
| 21  | 21.mp3   | Come, night; come, Romeo; come, thou day in night; for thou wilt lie upon the wings of night whiter than new snow upon a raven's back. | Romeo and Juliet, 3.2  |
| 22  | 22.mp3   | Give me my Romeo; and, when I shall die, take him and cut him out in little stars.                                         | Romeo and Juliet, 3.2                |
| 23  | 23.mp3   | Two loves I have of comfort and despair.                                                                                   | Sonnet 144                           |
| 24  | 24.mp3   | Let me not to the marriage of true minds admit impediments. Love is not love which alters when it alteration finds.       | Sonnet 116 (the grand finale)        |

Want a different running order, swap a quote, or reshuffle which
recording goes behind which door? Just edit the `DOORS` array in
`ye-olde-advente-calendar.html` to match — the filenames here only need
to stay `01.mp3`–`24.mp3` in order.
