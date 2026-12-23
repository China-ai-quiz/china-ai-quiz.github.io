# How big are Chinese AI companies?

A five-question guessing quiz by Cheryl Wu and Zilan Qian. For each question you guess how a Chinese AI
company (DeepSeek, Z.ai or Moonshot AI) compares with OpenAI or Anthropic. The quiz then shows the answer, its
sources and your score.

This is a draft.

## Play it

Open https://cherylwu3.github.io/rsi-quiz-china/. The page is published from this repository, so a change pushed to
`main` appears there after a minute or two. It asks search engines not to list it.

To guess, drag the bar or type in the box beside it. The box takes numbers (5,300 or $200k), fractions (1/100),
percentages (1%) and decimals. A fraction or percentage always means a share of the US company's figure.

An exact guess earns 100 points. A guess 2 times too high or too low earns 80, 3 times 70, 5 times 50, and 10 times or
more 0.

## Answers and sources

Spoilers below: play first if you want an honest score.

| Question | US company | Chinese company | Gap |
|---|---|---|---|
| Employees | Anthropic, about 5,300 (30 Sep 2026) | DeepSeek, about 400 (Jun 2026, estimate) | about 13× |
| Computing power | OpenAI, 1.8 million chips (end-2026, projected) | DeepSeek, 35,000 chips (end-2026, projected) | about 50× |
| Staff cost per employee, per year | Anthropic, $3.62 million (year to Sep 2026) | Z.ai, $195,000 (year to Jun 2026) | about 19× |
| Annualized revenue | OpenAI, $50 billion (early Oct 2026) | Moonshot AI, $1 billion (Aug 2026) | about 50× |
| Money raised from investors | Anthropic, $259 billion (to Nov 2026) | Z.ai, at least $10.9 billion (to Sep 2026) | about 24× |

Computing power is counted as the number of Nvidia B300 chips that would provide it. Annualized revenue is recent
revenue scaled up to a full year.

Each answer in the quiz links its sources, and the "Notes" under it explain how the figure was built. The numbers are
not equally solid:

- **Employees:** DeepSeek does not publish a headcount. The 400 comes from Revelio Labs, a workforce-data company. At
  least 317 people are named on DeepSeek's April 2026 technical report, which fits. But it may be too high: the
  Financial Times reported about 160 in March 2025, when Revelio's estimate was 323.
- **Computing power:** both figures are projections from one study by the Center for Technology & Statecraft, with wide
  80% intervals (1.4–2.4 million chips for OpenAI, 20,000–64,000 for DeepSeek). This pair is unusually far apart:
  across the five leading AI teams in each country, the study puts the US lead at about 10×.
- **Staff cost:** both figures include stock pay. Anthropic's counts about $7.5 billion of stock grants whose cost it
  could book only when it went public in November 2026. Without them the gap is about 8×, but including them is probably
  the closer comparison.
- **Revenue:** both figures come from anonymous sources cited in the press.
- **Money raised:** from company filings. Z.ai's total is a lower bound.

## Design

The look is modeled on the Japanese designer Kazumasa Nagai: black and white plus mustard, rust red and teal, with
rounded frames and tapering corners as on his 1960s covers. The results screen borrows the white cover, spotted creature
and paper band of a book about his work. The drawings are original. Zilan had the idea for the front page logo collage
and wrote the score titles.

Fonts: Archivo for text and Besley for the large figures.

## Files

- `index.html`: the whole quiz. The questions, answers, notes and sources are in the list called `Q` near the top of
  the script.
- `card.png`: the preview image shown when the link is shared. It is made from `card.html`; the command is in a comment
  at the top of that file.

The logo shapes come from Lobe Icons (MIT license, included in the files). The logos belong to their owners.

The page can record guesses anonymously through a Google Form, but that is switched off, so no guesses are sent anywhere.

A sign saying "You beat x% of people on this question" is also built but switched off. It needs a Google Form to collect
answers and a published summary of them; the settings are in `CROWD` in the script. It appears only once a question has
100 answers.
