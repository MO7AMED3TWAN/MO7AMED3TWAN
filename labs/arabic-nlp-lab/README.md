# Arabic NLP Lab

**Design brief · Experiment 01**

Can a search engine find the right help article when the question is in Egyptian Arabic and the article is in Modern Standard Arabic?

| What someone might say | Article to retrieve |
| --- | --- |
| النت فصل تاني | استكشاف انقطاع الاتصال بالإنترنت |
| عايز أغيّر الباسورد | تغيير كلمة المرور |
| نسيت الباسورد ومش عارف أدخل | استرداد الحساب عند نسيان كلمة المرور |

The last two queries share a keyword. Sending a locked-out user to a settings page would still be a bad result.

## The first comparison

I'll write a small set of fictional help articles and label the correct passage for each query. Each intent will have a formal version, an Egyptian version and a noisy transcript. I'll keep paraphrases of the same intent together when splitting the data.

1. Start with BM25 on the original text.
2. Repeat after removing diacritics and normalizing alef variants.
3. Compare dense retrieval and a hybrid ranking against both baselines.

I'll report top-one accuracy and recall at five for each group, then publish examples where normalization helped or hurt. A later speech test will compare the same spoken query before and after transcription.

[How I test Egyptian Arabic speech recognition](https://www.3twan.com/blog/egyptian-arabic-speech/)
