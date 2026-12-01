# Data Sheet

ITAI 3375, Curating Data for AI Optimization, Lab 04


### Dataset identification

| Your name                | Willie Breaux                                                                                                              |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Date**                     | September 18, 2026                                                                                                         |
| **Dataset name**             | Most Streamed Spotify Songs 2023 (spotify-2023.csv)                                                                        |
| **Publisher**                | Nidula Elgiriyewithana, individual Kaggle account. No organisational affiliation shown. Not published by Spotify.          |
| **Web address**              | https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023                                                    |
| **Version or date accessed** | Version 1, the only version listed. Last updated 3 years ago. Accessed September 18, 2026. DOI 10.34740/kaggle/dsv/6367938 |


## 1. Motivation

*Why does this dataset exist and who paid for it? What task was it created for? Who created it and who funded it? What gap was it meant to fill?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Purpose:</strong> could not be determined. No creator statement, funder, institution, sponsor, or research question appears anywhere on the page.</p>
<p><strong>What the page states:</strong> the description calls it a comprehensive list of the most famous songs of 2023 as listed on Spotify and claims more features than similar datasets. It lists five suggested use cases: music analysis, platform comparison, artist impact, temporal trends, cross-platform presence. These are suggestions to downloaders, not a statement of purpose.</p>
<p><strong>Stated gap:</strong> "more features than similar datasets." Comparison to unnamed alternatives. No described need.</p>
<p><strong>Contact attempt on record:</strong> Kaggle user fgjspaceman asked in the discussion tab three years ago when, where and how the data was collected, and whether it was the publisher's own work or already available to grab. 0 replies.</p>
<p><strong>Where I looked:</strong> dataset description, Provenance section, Collaborators and Authors metadata, discussion tab.</p></td>
</tr>
</tbody>
</table>


## 2. Composition

*What is actually in it? What does one row represent? How many rows and how many fields? What does each field mean? Does it contain data about people? What is missing, and is the missing part random or patterned?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Unit of observation:</strong> one song, with chart and streaming figures across Spotify, Apple Music, Deezer and Shazam, plus audio characteristics.</p>
<p><strong>Size:</strong> 1 file, 24 columns, 106.27 kB. The page states no row count. Summing distribution buckets for any numeric column gives 953, consistent across all columns. The track_name column reports 943 unique values, implying approximately 10 repeated titles; SPIT IN MY FACE! by ThxSoMch appears twice with different figures. Row count not confirmed by download.</p>
<p><strong>Fields (24):</strong> track_name, artist(s)_name, artist_count. Release date split across released_year, released_month, released_day. Spotify: in_spotify_playlists (playlist appearances), in_spotify_charts, streams (total plays). Apple Music: in_apple_playlists, in_apple_charts. Deezer: in_deezer_playlists, in_deezer_charts. Shazam: in_shazam_charts. Musical: bpm (tempo), key, mode (major or minor). Audio characteristics as percentages: danceability_%, valence_% (positivity), energy_%, acousticness_%, instrumentalness_%, liveness_% (live-performance presence), speechiness_% (spoken word).</p>
<p><strong>Undefined fields:</strong> the seven percentage fields are named but not defined. No scale, no measurement method. These names match Spotify Web API audio-feature fields exactly. A user asked for definitions three years ago; no reply.</p>
<p><strong>Data about people:</strong> yes. Every row names at least one living artist; artist_count reaches 8 named artists on one track. Named individuals include Taylor Swift (4 percent of rows), The Weeknd (2 percent), Bad Bunny, Peso Pluma, Karol G, Rosalía. Not aggregated or anonymised. Commercial performance figures are attached to named individuals.</p>
<p><strong>Missing data is patterned, not random.</strong></p>
<p><strong>Text corruption:</strong> non-ASCII characters replaced with replacement characters; many fields also truncated mid-word. Sample 1, first 100 rows of preview: 8 affected. Sample 2, approximately 65 rows from a later section: approximately 20 affected, roughly 30 percent. The two rates differ substantially; I did not determine whether this is uneven distribution of non-English artists or a wider criterion on the second pass. File-wide rate unknown, not counted across all 953 rows. Every affected row involved a non-ASCII character.</p>
<p><strong>Total loss:</strong> two track names consist entirely of replacement characters. Both Japanese titles (YOASOBI, Fujii Kaze).</p>
<p><strong>Parsing failure:</strong> Love Grows (Where My Rosemary Goes) by Edison Lighthouse has metadata text in the streams field reading BPM110KeyAModeMajorDanceability53Valence75Energy69Acousticness7Instrumentalness0Liveness17Speechines. Multiple columns collapsed into one cell.</p>
<p><strong>Factual errors:</strong> Riptide by Vance Joy carries released_year 1975; actual release 2013. The released_year minimum of 1930 comes from a 2023 track. Sigue by Ed Sheeran and J Balvin is dated 1996.</p></td>
</tr>
</tbody>
</table>


## 3. Collection

*Where did it come from? How was it gathered, and by whom? Over what time period? Was anyone asked for consent, and how? What was left out?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Documentation, in full:</strong> the Provenance section has three fields. Sources reads "multiple data sources." Collection Methodology reads "Python." Citations is blank. That is the entire record.</p>
<p><strong>Assessment:</strong> "multiple data sources" names nothing. "Python" is a language, not a method. No agency, API, site, date range, query, or filtering rule is stated.</p>
<p><strong>Inferred origin:</strong> the seven audio-characteristic field names match Spotify Web API audio-feature fields exactly. Strong evidence of API origin. Apple Music, Deezer and Shazam figures indicate at least four platforms. Not confirmed by the publisher.</p>
<p><strong>Time period:</strong> not stated. No collection date, snapshot date, or range. Temporal Coverage Start and End are blank in the metadata. Stream counts are moving values; a stream count with no capture date cannot be interpreted. This is the most consequential missing field.</p>
<p><strong>Consent:</strong> none recorded. No mention of consent, permission, platform licensing, or artist contact. Hundreds of named living individuals appear with commercial performance data attached. Spotify's Developer Policy restricts use of API content; the page does not acknowledge those terms.</p>
<p><strong>Exclusions:</strong> not stated. No selection threshold, ranking rule, or cutoff for how 953 songs were drawn from Spotify's catalogue. The population this sample represents cannot be determined.</p></td>
</tr>
</tbody>
</table>


## 4. Processing

*What was done to it before you got it? What was cleaned, removed, corrected, or combined? Is the raw version still available? What decisions cannot be reversed?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Documented processing:</strong> none. No cleaning log, changelog, merge note, or join description. "Python" under Collection Methodology is the only trace.</p>
<p><strong>Processing established from the file:</strong> four platforms' figures combined into single rows keyed on song, so a join occurred. Release date split into three fields, which no chart or API returns natively. Audio features converted to whole-number percentages, implying 0-1 decimals were multiplied and rounded, with permanent precision loss.</p>
<p><strong>Irreversible:</strong> encoding damage cannot be undone from the file; original bytes are replaced with a generic replacement character, and the two erased Japanese titles are unrecoverable. Truncation cuts through broken multi-byte characters in two rows, indicating truncation occurred after the encoding damage.</p>
<p><strong>Raw version:</strong> not available. Version 1 only. No source files, repository, or code published.</p>
<p><strong>Downstream note:</strong> at least one derivative exists on Kaggle under a different publisher, with the same row order, same distributions, same corrupted rows, and a different licence. Its corruption appears in a more expanded form, indicating one further encoding round trip. A user searching for this data may find the copy rather than the original.</p></td>
</tr>
</tbody>
</table>


## 5. Uses

*What should and should not be done with it? What has it already been used for? What is it well suited to? What would be actively unsafe or misleading? Which groups would it represent badly?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Reported use:</strong> Learning 346, Research 106, Application 54, LLM Fine-Tuning 6. 133,000 downloads, 621,000 views. Kaggle Usability 10.00. 93 users tagged it Clean data.</p>
<p><strong>Suitable for:</strong> practising data loading, cleaning and visualisation in a classroom setting, which is most of the reported use. Also usable as a teaching example of undocumented provenance.</p>
<p><strong>Unsuitable use 1: training or fine-tuning any machine learning model.</strong></p>
<p>Spotify's Developer Terms prohibit using Spotify content to train a machine learning or AI model, or ingesting that content into one. A post on Spotify's developer forum states the restriction took effect 8 May 2023 under Developer Terms IV.2.a.i and Developer Policy III.14, predating this dataset. The Developer Policy separately prohibits analysing Spotify content to create derived listenership metrics; a ranked stream-count table is that. Six users report LLM fine-tuning use. Sources: <a href="https://developer.spotify.com/terms"><u>developer.spotify.com/terms</u></a>, <a href="https://developer.spotify.com/policy"><u>developer.spotify.com/policy</u></a>.</p>
<p><strong>Unsuitable use 2: anything requiring accurate artist or track names, particularly non-English.</strong></p>
<p>8 to 30 percent of sampled rows carry damaged text; two tracks have no title. Any search, lookup, join, match or display on these fields fails on those rows. A join to another music dataset on artist or track name will silently drop or mismatch every corrupted row.</p>
<p><strong>Unsuitable uses 3 and 4: commercial or published work, and trend analysis over time.</strong></p>
<p>No licence exists to comply with, so publishing or selling on this data proceeds without established permission, in addition to the Spotify terms above. The released_year field carries demonstrable errors (Riptide 1975 for a 2013 release; a 2023 track dated 1930 setting the distribution minimum), which any year-based trend analysis inherits.</p>
<p><strong>Groups represented badly: non-English-language artists, systematically.</strong></p>
<p>Every corrupted row involves a non-ASCII character; every artist name in basic Latin characters survived intact. Damage falls on Spanish and Latin American artists (Rosalía, CORAZÓN VA, Después), Brazilian and Portuguese artists (Marília Mendonça, Novo Balanço), Turkish artists, and most severely Japanese artists, where two track names are gone. Accented European names are damaged, including Beyoncé and Michael Bublé.</p>
<p>This is not random error affecting some rows. It is a processing failure whose damage falls entirely on artists whose names and titles are not written in plain English characters. Any analysis of who appears in this dataset, or any product displaying these names, presents non-English artists as broken or missing while presenting English-language artists correctly.</p></td>
</tr>
</tbody>
</table>


## 6. Distribution and maintenance

*Who may use it and who keeps it alive? What licence applies? Who owns it and who do you contact? Will it be updated? What happens if an error is found?*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Licence:</strong> could not be determined. The field reads "Other (specified in description)." The description contains no licence terms: it has a description, feature list, suggested use cases and a request for upvotes. The field points to a document that does not exist. Commercial use, redistribution and derivative works are all unaddressed.</p>
<p><strong>Underlying terms:</strong> if the data came from the Spotify API, as field names indicate, Spotify's Developer Terms and Developer Policy govern it, and the publisher held no authority to license it onward regardless of the field's contents.</p>
<p><strong>Owner and contact:</strong> Nidula Elgiriyewithana, listed as Owner and Author, Bio "Owner." No email, institution or external link. The only routes are the Kaggle discussion tab or a Kaggle message, both requiring an account. I did not contact the publisher; I chose not to create an account or use a personal email address. This avenue remains open to a future reviewer.</p>
<p><strong>Contact record:</strong> one public question (fgjspaceman, three years ago, six specific questions about collection and field definitions) has 0 replies. The publisher has been silent on the record for three years across 133,000 downloads.</p>
<p><strong>Updates:</strong> Expected update frequency states Annually. Last updated 3 years ago. Cadence missed three times. The publisher subsequently released a separate 2024 dataset rather than updating this one.</p>
<p><strong>Error handling:</strong> no errata process, issue tracker, correction log, or versioning beyond Version 1. The errors in Section 2 have persisted three years, during which the file was tagged Clean data by 93 users and scored Usability 10.00.</p>
<p><strong>DOI:</strong> 10.34740/kaggle/dsv/6367938, Kaggle-minted. Confers citability, not permission and not quality.</p></td>
</tr>
</tbody>
</table>


### What I could not determine

*List everything you were unable to establish, and say where you looked. This section is graded.*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>1. Purpose, creator and funding. Looked in: description, Provenance, Collaborators and Authors metadata, discussion tab. Nothing beyond the Kaggle username.</p>
<p>2. Actual data source. Sources reads "multiple data sources" and names none. Field names match the Spotify Web API and a commenter reached the same conclusion three years ago, but the publisher has never confirmed it. Looked in: Provenance, description, discussion tab, file preview.</p>
<p>3. Collection date. No collection date, snapshot date or range anywhere. Most consequential gap, because stream counts are moving values. Looked in: description, Provenance, Coverage metadata (Temporal Coverage Start and End both blank).</p>
<p>4. Definitions and measurement method for the seven percentage fields. Asked publicly three years ago; no reply. Looked in: About this file column descriptions, description, discussion tab.</p>
<p>5. Selection criteria and exclusions. No threshold, ranking rule or cutoff stated, so the population sampled cannot be identified. Looked in: description, Provenance.</p>
<p>6. Confirmed row count. Not stated on the page. 953 derived by summing distribution buckets and cross-checking across columns. File not downloaded. The 943 figure shown is unique track names, not rows.</p>
<p>7. File-wide corruption rate. Two samples gave 8 of 100 and approximately 20 of approximately 65. Whether that difference reflects real distribution or inconsistent counting criteria was not determined; all 953 rows were not counted.</p>
<p>8. Whether any licence was ever intended. The field promises terms in the description; the description has none. Whether this was an error, an omission, or deliberate cannot be established. Looked in: licence field, full description, Metadata panel, discussion tab.</p>
<p>9. Whether the publisher would respond today. Not contacted, for the reasons in Section 6. The one public question went unanswered for three years, which is evidence about the past only.</p>
<p>10. Accuracy of the audio feature values against their source. Even assuming Spotify API origin, the values cannot be verified against what the API returned, because the raw version was never published.</p></td>
</tr>
</tbody>
</table>


### Downstream guidance for a first-time user

*Short guidance for someone about to use this dataset.*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>1. Do not use it for anything published, sold or shipped. No licence exists. The field says terms are in the description; the description has none. The data appears to originate from Spotify's API, whose Developer Terms bind you and which the publisher had no authority to waive.</p>
<p>2. Do not train a model on it. Spotify's Developer Terms prohibit using their content to train machine learning models, effective before this dataset was published. Six users report doing it anyway.</p>
<p>3. Fix or flag the text fields first. 8 to 30 percent of rows carry corrupted or truncated names, and the damage falls almost entirely on non-English artists. Two tracks have no title. A join on artist or track name will silently drop non-English artists from your results.</p>
<p>4. Do not trust released_year. Riptide is dated 1975 and is from 2013. At least one 2023 track is dated 1930. Verify any year you rely on.</p>
<p>5. There is no capture date for the stream counts. The period these figures cover cannot be established.</p>
<p>6. Nobody maintains it. Annual updates are promised; none in three years. No reply to the discussion tab in that time. There is no one to report an error to.</p>
<p>7. Fine for practising loading, cleaning and plotting. It is a useful teaching file precisely because it is broken in documented ways.</p></td>
</tr>
</tbody>
</table>
