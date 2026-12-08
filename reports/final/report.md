# CiteCheck: Final Report

Team: Vyom (Product), Sakshaat (Engineering), Sahil (Data and Evaluation), Ritika (Users and Research), Hassan (Operations)

Code: github.com/Lord2709/citecheck. Live product: https://citecheck-877770798089.us-east4.run.app

## 1. Problem and users

When you write a paper, almost every sentence that cites another paper makes a small promise: the paper you cited really says this. Checking that promise takes time. You have to find the paper, which is often behind a paywall, then find the right passage, then decide whether it backs up your sentence. A reference list with 40 entries can take a whole day, so most citations never get checked.

Our users are students and researchers who cite papers every week. Today they read the abstract and guess, read the whole paper, or ask a chatbot. Google Scholar and Semantic Scholar find papers well, but do not tell you whether a paper supports one specific sentence. A chatbot gives a smooth answer not tied to the cited paper, so it can invent support.

Our pitch: CiteCheck checks every citation against the paper behind it, and helps you find the right papers when you start a new research direction. The main job is checking citations. The second, Find papers, turns a topic description into a list of papers.

## 2. Product

On the website you paste a paragraph with its reference list, or upload a PDF that has real text in it (scanned PDFs do not work). For every citation you get a card with one of four answers:

- Supported: the paper backs up your sentence.
- Contradicted: the paper says the opposite.
- Not enough evidence: we found nothing for or against. If we only read the abstract, the card says so.
- Could not check: we could not read the paper or the page.

Each card shows the paper we read and the sentences that decided the answer, so you can check our work. You can mark each answer right or wrong, and download a report. Figure 1 shows the steps behind one answer.

1. We find the sentences that cite something and read the reference list.
2. We find the cited paper, using its DOI or arXiv link if there is one. Otherwise we search Crossref by title, and accept a match only if an author and the year also agree. If not, we say the closest match is a different paper instead of judging against the wrong one. If no paper matches but there is a web address, we read that page.
3. We get the paper's abstract from OpenAlex, Semantic Scholar, arXiv, Crossref or Europe PMC.
4. A small model we trained picks the three sentences in the paper closest to your sentence.
5. A second model we trained reads those sentences next to yours and answers Supported, Contradicted or Not enough evidence. If it is less than 50% sure, it says Not enough evidence instead of guessing.
6. If the abstract is not enough, we read the free full text when there is one (arXiv, Europe PMC or Unpaywall) and judge again. If a citation fails, we suggest another paper.

![The steps behind one answer](images/architecture_plain.png)

Figure 1. What happens behind one answer.

Find papers works the other way around. You describe your research direction in a sentence or two, for example "brain age prediction using UK Biobank MRI data". CiteCheck searches OpenAlex, Semantic Scholar and arXiv, merges the results (you choose 5, 10, 15 or 20 papers, 10 by default), and shows the sentence that makes each paper relevant.

The site is built with React and FastAPI, runs on Google Cloud Run, and uses Supabase for sign-in and storage. Our models run on a normal processor, so we pay no per-request fee to any language-model company and your text is never sent to one. We do use hosting: about $110 a month of Google Cloud credit from a free trial that ends on January 25, 2027. After that the site goes offline unless someone pays for it.

## 3. NLP method and evaluation

### What we trained and tested on

We used SciFact (Wadden et al., 2020), a public set of about 1,400 scientific claims written by experts. Each claim is labeled Support, Contradict or Not enough info against 5,183 paper abstracts. The claims are licensed CC BY 4.0 and the abstracts ODC-By 1.0. We used the official training and development sets, because the real test answers are not public. Of the 809 labeled training claims, we trained on 609 and kept 200 aside to choose settings such as the 50% cut-off. The 300 development claims were used only to report scores.

### How we scored it

Our main score is macro-F1. It runs from 0 to 1, higher is better, and it averages how well we do on each of the three answers, so a model cannot look good by always guessing the most common one. Each score comes with a 95% confidence interval, a range that shows how much it could move, because 300 claims is not many.

We also watch one safety number: the share of unsupported claims that we wrongly mark as Supported (the false-SUPPORT rate). It is the worst mistake we can make, because it tells a writer a bad citation is fine. We set a ceiling of 15% for it after seeing the first baseline results and before training anything.

### How it did

![Scores on the 300 development claims](images/results_plain.png)

Figure 2. Scores on the 300 development claims.

| System | Score (likely range) | Wrongly marked Supported |
| --- | --- | --- |
| Always guess the most common answer | 0.181 (0.162 to 0.200) | 0.0% |
| Word overlap (counts shared words) | 0.520 (0.456 to 0.580) | 22.2% |
| Off-the-shelf model, no training from us | 0.603 (0.545 to 0.660) | 10.8% |
| Our trained model | 0.693 (0.636 to 0.749) | 6.8% |
| Our trained model plus sentence picker (on the site) | 0.736 (0.684 to 0.784) | 9.1% |

Training clearly helped. The site's system scores 0.133 higher than the off-the-shelf model, and the range for that gain (+0.078 to +0.186) stays above zero. The sentence picker added 0.042, but its range (-0.003 to +0.084) touches zero, so we cannot be sure it helps. We shipped it because it scored best, though it raised the wrongly-Supported rate from 6.8% to 9.1%.

When we give the system the right paper, as the site does when you give a reference, the score is 0.782 (0.728 to 0.832) and 6.2% of unsupported claims are wrongly marked Supported. One claim takes about 0.08 seconds on a graphics card and about 1.8 seconds on a laptop processor, which is the kind of hardware the site uses. A teammate re-ran the shipped model on a laptop and got identical answers (PR #40).

Two things we tried did not help. A second search that matches meaning, not words, found the right paper slightly more often (87% against 84% in the top 3), but the score dropped to 0.587 and wrongly-Supported rose to 14.8%. A bigger model scored 0.720 with 12.5% wrongly Supported. We used neither.

### Where it fails

- It misses contradictions. It finds 62.5% of claims where the paper says the opposite, and 18 of the 64 contradicting claims were marked Not enough evidence.
- Most of the lost score is in the judging step. With the right paper handed over the score is 0.782, and with the right sentences too it is 0.866. So finding the paper costs 0.046, picking sentences 0.085, and judging 0.134.
- SciFact is not the real world. It is biology and medicine with clean single-sentence claims, while real papers cite security, machine learning and systems work in messy sentences. On a first check with 40 real citing sentences, an earlier version scored 0.278. The answers had not been reviewed by a person, so this is not a proper result, but it shows the gap.
- The confidence it shows is not a real chance of being right (calibration error 0.166, in eval/results/finetuned_nli_selector_v2_capped/calibration.md). At 80% to 95% confidence it was right only 25% to 46% of the time (19 answers). Above 99% it was right about 96% of the time (92 answers).
- Our headline score is probably a little high: we tried several trained versions on the same 300 claims and shipped the best.

## 4. User evidence

Six people from outside our team used the running site on their own writing or on tests they made, on topics from wireless sensor security to agentic AI security. The evidence is in the repo (evidence/session10 and session11) with names removed.

- U02 (Nov 4, from site logs) pasted a paragraph that cited with numbers like [3]. Two tries read no citations at all, yet the site said it was done. The third try worked, and U02 marked all five answers as right.
- U03 (Nov 10, from site logs) checked 6 citations in 101 seconds: 4 Not enough evidence, 1 Supported (barely, 50.2% sure) and 1 Contradicted.
- P04 (Nov 16, screenshots and feedback) tried to upload a whole paper and was told it was too long. In a pasted section, 2 of 4 cited papers had no free abstract.
- P05 (Nov 17, written test) wrote 10 claims, 3 of them false on purpose, and judged every answer. We were right on 2 of 10, and none of the 3 false claims came back Contradicted. A 1998 paper was matched to an unrelated 2007 paper.
- P06 (Nov 17, screen recording) checked 20 citations: 1 Supported, 1 Contradicted (which looks wrong to us), 10 Not enough evidence and 8 that could not be checked. PDF headings got mixed into cited sentences.
- P07 (Nov 17, screenshots) searched for papers four times. The last search showed arXiv results only, because two other services did not answer.

![P05's results](images/user_p05_results.png)

Figure 3. P05's results. The three false claims came back as Not enough evidence.

Each change below came from one of these sessions and is merged on main:

| Evidence | What we changed | PR |
| --- | --- | --- |
| P04, U02: abstract-only answers, a refused PDF, a missing reference list | Each answer says what was read, whole-paper PDFs work, and there is a separate reference box | #44 |
| U03: no way to rate a found paper | Yes and No buttons on Find papers | #44 |
| P05, P06: wrong paper matched | A match must agree on an author and the year | #47 |
| P06: headings in cited sentences | Headings and figure labels removed, PDF library version fixed | #50 |
| P05, P06: web-page citations unchecked | The page itself is read when no paper matches | #53 |
| P07: search missing sources | A check that shows whether search keys are set, plus setup steps | #49 |

### What we have not shown

We did not put the updated site back in front of P05 or the others, so we cannot say the fixes help. P05's main request, catching false claims, is not fixed. A separate cut-off for contradictions (PR #55) and a training option that weights them more (PR #48) are in the code, but neither is switched on for the site. Only P05 judged every answer, so for 24 of the 34 citations in the last round we do not know if we were right. Six people is a small group, and we have not measured how good Find papers is: two of nine searches returned no papers.

## 5. Ethics and limitations

### Data rights

SciFact is licensed for this use (CC BY 4.0 claims, ODC-By 1.0 abstracts). The base models we started from are MIT or Apache-2.0 according to their model cards (we did not check the licenses of their training data). We only read full text from free, legal copies, never get around a paywall, and for web pages we fetch only public addresses, check every redirect and read at most 2 MB.

### Privacy

A draft may be unpublished work. You sign in with a code we email you. Two tick boxes at sign-up are off by default: one lets us log your use for research, the other lets us keep the text you paste. Without them we do not keep your text. Research exports use scrambled ids and no free text. Emails and phone numbers are removed before anything is logged, and you can delete your data from the Account page. 

### Bias

SciFact is English, biology and medicine, and favors well-known, well-indexed work. Our tests in other fields did much worse, so we do not claim CiteCheck works everywhere. Free text is also uneven: for 18 papers cited on the live site, an abstract was free for 16 and the full text for 13. So answers are weakest for paywalled or niche papers, and most rest on the abstract alone, which every card says.

### When the model is wrong

A wrong Supported is the dangerous mistake, because it makes a writer feel safe. On SciFact 9.1% of unsupported claims were marked Supported, and it is probably higher on real writing. To limit the harm, the model says Not enough evidence when unsure, every answer shows its sentences and says when only the abstract was read, every answer has a right or wrong button, and when a citation fails we suggest a paper instead of swapping it ourselves. Do not read the confidence numbers as chances. CiteCheck helps you decide what to read next. It does not replace reading the paper.
