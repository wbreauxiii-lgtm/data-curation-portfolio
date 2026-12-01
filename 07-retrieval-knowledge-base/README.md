# Retrieval and knowledge bases

**The question:** when a retrieval system fails to find the answer, why did it fail?

**What I did.** Built a small retrieval system over a document collection, then diagnosed its failures against four causes: the content was never there, the chunking split the answer in half, the wording never matched, or stale content outranked the current version.

**What I learned.** Most of the time the retrieval was working correctly and the *preparation* was wrong. Chunking in particular: split a document at a fixed length and you will sometimes cut an answer down the middle, and the system then confidently returns half of it.

**A mistake worth recording.** My first chunking filter had a minimum length threshold that silently deleted every short chunk, including the ones holding reference numbers. The system then could not answer questions about them and the logs showed nothing wrong. I lowered the threshold and made the drop count visible, which is the real fix: not the threshold, but the fact that nothing had reported the deletion.

**Files**
- `retrieval-analysis.docx`
- `knowledge-base.ipynb`
