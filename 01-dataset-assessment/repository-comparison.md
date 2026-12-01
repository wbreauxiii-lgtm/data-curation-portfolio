# Willie Breaux

ITAI 3375, Lab 03: Compare Three Repositories for One Task

September 11, 2026. I checked every source listed here on that date.


### The task I picked

The Harris County Flood Control District needs to pick which twelve bayou segments to prioritize for channel improvement in the next capital cycle. To do that, staff need historical flood extent and gauge height records by bayou segment, across Harris County, going back at least twenty years, updated at least once a year. The results get published in a capital plan that justifies bond spending.

Each piece of that is something a repository can fail. The unit is the bayou segment, so anything that only reports at a single point or at county level does not fit. Twenty years rules out anything recent only. Annual updates test maintenance. And because the plan gets published, permission to redistribute the data is required, which is what makes the license check matter instead of just passing by default.

One thing worth saying up front. The task makes HCFCD the agency doing the deciding, and HCFCD is also one of the three repositories evaluated here. So the agency would be grading its own data. That is a conflict, and naming it is better than leaving it sitting there.


### The three repositories

These are three different kinds of institution, not three general data sites.

USGS National Water Information System, at [<u>waterdata.usgs.gov</u>](https://waterdata.usgs.gov/). A federal science agency that measures water.

FEMA Flood Map Service Center, at [<u>msc.fema.gov</u>](https://msc.fema.gov/portal/home). A federal regulatory agency that maps flood hazard zones for the National Flood Insurance Program.

Harris County Flood Control District, at [<u>hcfcd.org</u>](https://www.hcfcd.org/), plus their MAAPnext mapping program at [<u>maapnext.org</u>](https://www.maapnext.org/). A regional special district that runs and models the local drainage system.

They collect different things for different reasons under different legal authority. Science, insurance, and local operations. That turned out to matter, because all three failed in completely different ways.


### USGS


### License

USGS data is in the public domain. It can be used commercially, republished, and built on. They ask for credit but do not require it. The page does say that not everything on their sites is public domain, because they sometimes use third-party photos and graphics, and those get marked. Their logo is trademarked separately. Reaching this took four pages from the footer: Legal, then Policies and Notices, then Information Policies, then Copyrights and Credits. Nothing along the way is labeled "License." Source: [<u>usgs.gov/information-policies-and-instructions/copyrights-and-credits</u>](https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits).


### Provenance

Provenance here is well documented. Sensors record every 15 minutes. Data comes in by telemetry, though some locations cannot transmit automatically and those come in late. Daily values get calculated from the continuous readings. Staff go out and take field measurements by hand to calibrate the sensors and build rating curves. Discharge is not measured directly. It gets calculated from water height using those rating curves. So if a curve gets recalibrated later, old published numbers can change. Source: [<u>waterdata.usgs.gov/data-collection-categories</u>](https://waterdata.usgs.gov/data-collection-categories).


### Quality

The Texas page has a banner at the top that says the data is provisional. That is not buried, it is the first thing on the page. Harris County discharge locations reporting in the last 120 days came to 44. Of those, 9 had a last reading older than the review date. Four of the nine stopped on the same day, July 24, 2026, about seven weeks before I looked. Their last readings were 3150, 210, 2000 and 1820 cubic feet per second, and other gauges on those same bayous were reading far lower on the review date. That looks like gauges going offline during high water, but the page does not say so and this review does not claim it.


### Coverage

This is where USGS does not work for the task. USGS measures at gauge points, not along bayou segments. Brays Bayou has four discharge gauges and Buffalo Bayou has five. A bayou is miles long, so everything between gauges goes unmeasured. USGS also publishes no flood extent at all, only water height and flow. On the twenty year requirement there is a shortcut: USGS will not show a condition estimate for a location with less than 20 years of daily data. So I counted: 23 of the 44 currently reporting Harris County discharge locations showed one, which is 52 percent. The other 21 did not. Switching the filter to all possible years returned 46 instead of 44, so only 2 are historical only, and those two could not be checked against the 20 year rule from that view.


### Maintenance

Maintenance was the strongest of the five checks for USGS. 44 of 46 Harris County discharge locations reported on the review date, and statewide 600 of 681 reported in the last 120 days. Support is an actual staffed desk with hours posted, weekdays 9:00 AM to 6:00 PM Eastern, which is 8 to 5 in Houston. The contact form carried the exact page URL and filter settings into the request automatically. USGS also lists an employee phone book, a directory of officials, and a directory of offices and science centers if you need to go further. Sources: [<u>waterdata.usgs.gov/questions-comments</u>](https://waterdata.usgs.gov/questions-comments) and [<u>answers.usgs.gov</u>](https://answers.usgs.gov/).


### FEMA


### License

The Map Service Center has no terms link anywhere on it. The governing policy sits two levels up on the main FEMA site. It says that most material on FEMA.gov is free of copyright and can be copied and distributed without permission, and they appreciate a citation. The exception they list is photos or graphics that are licensed or restricted, which have a copyright or photo credit on them. Commercial use and derivative works are not mentioned at all. The problem is that this reads like a policy about website content, not data products, and the only exception named is images. Flood maps are not images in that sense. So I could not determine whether a FIRM can be republished or built on. The page also twice calls the site "this blog," which suggests old boilerplate that was never rewritten. Last updated May 1, 2023. Source: [<u>fema.gov/about/website-information</u>](https://www.fema.gov/about/website-information).


### Provenance

There is no single page explaining how a FEMA map gets made. The methodology lives in the Flood Insurance Study report for each community, so it has to be found per community. Other agencies' content does end up in FEMA products. Coastal Barrier Resources System boundaries show up on FEMA maps but the official versions are maintained by U.S. Fish and Wildlife. The basemap in the map viewer credits USGS orthoimagery. And the biggest one: Harris County Flood Control District is a Cooperating Technical Partner and one of their staff chairs FEMA's Technical Mapping Advisory Council. The 2007 Harris County maps came out of an HCFCD project. So for Harris County, FEMA publishes the map but did not originate it.


### Quality

These maps are projections, not measurements. FEMA defines Base Flood Elevation as the computed elevation water is anticipated to reach in a 1 percent annual chance event, and that number sets insurance premiums. There is also a trap in the portal. The FIRMette product includes any Letters of Map Revision since the effective date. The Download FIRM Panel product does not, and FEMA says so right on the page, it is static as of the effective date. Same address, same portal, two official downloads, different answers depending on which button you press.


### Coverage

FEMA maps at parcel level, which is a lot closer to what I need than gauge points. But the panels are not on the same schedule. Three Harris County locations searched returned three panels. Panel 48201C0860L is effective 6/18/2007 and has 68 recorded changes on it, 2 revisions, 64 amendments and 2 revalidations. Panel 48201C0715M is effective 1/6/2017 with 13 changes. Panel 48201C0885N is effective 5/2/2019 with 5 changes. Ranking twelve segments using maps from 2007, 2017 and 2019 would partly be ranking how recently each area was studied, not how bad the flooding is. The 2007 panel predates Harvey by ten years. FEMA also gives projected extent, not the historical extent the task asks for.


### Maintenance

FEMA has three revision processes, a public Flood Studies Tracker showing active updates, and an email subscription for new products in a given community. That is better notification than USGS offers. The MSC home page also warns that anything downloaded may change or be superseded. The downside is that a base panel can stay effective for 19 years while 68 separate amendment documents pile up on top of it, so establishing what a panel says today is real work. Contact: [<u>msc.fema.gov/portal/resources/contact</u>](https://msc.fema.gov/portal/resources/contact), FEMA-FMIX@fema.dhs.gov, or 1-877-336-2627.


### Harris County Flood Control District and MAAPnext


### License

There are two documents and neither one is a license. The map system page has a disclaimer that says HCFCD makes no guarantee about availability, accuracy, completeness, currency or suitability, and disclaims liability for anything you do based on the site. That limits their liability. It grants no permission. The site level Terms of Use is worse: generic commercial boilerplate. It says the agreement is governed by the laws of the State of Washington with venue in San Mateo County, California, for a Texas government agency. It talks about bulletin boards, chat areas and news groups they do not run. It reserves the right to change the charges for using the site when there are no charges. It mentions their affiliated companies and Internet businesses. What it does say clearly is "Any rights not expressly granted herein are reserved," and the footer says all rights reserved. Two clauses matter for this task specifically. Users may not obtain materials through any means not intentionally provided, which blocks bulk downloading. And advice from the site is not to be relied on for financial decisions, which a bond justification is.


### Provenance

Provenance here was the best documented of all three. MAAPnext started in 2019, paid for with FEMA grants and local Harris County money, run by HCFCD with FEMA and 35 local floodplain administrators. The inputs are named: 2018 LiDAR terrain at three foot resolution, which they say is nine times more detailed than what they had; 2018 land use and impervious cover from aerial imagery; NOAA Atlas 14 rainfall estimates; Army Corps HEC-HMS and HEC-RAS modeling software; and streamflow and gauge records from the Harris County Flood Warning System. They publish four methodology white papers, all about rainfall inputs, dated December 2019. They also state their vertical datum up front, NAVD88 with Geoid 12B. USGS does not, and its Texas gauges use both NAVD 1988 and NGVD 1929. Sources: [<u>maapnext.org/data</u>](https://www.maapnext.org/data) and [<u>maapnext.org/Technical-Resources-Page</u>](https://www.maapnext.org/Technical-Resources-Page).


### Quality

HCFCD says they calibrated the models against rainfall, flow and water surface data from past storms recorded by the Flood Warning System, then validated against separate storm events that were left out of calibration on purpose. Holding back data to test against is the right way to do it, and neither USGS nor FEMA described anything like that for their own products. The catch is that this is HCFCD describing its own work on its own website. The outside check is supposed to be FEMA's review, and that has not happened yet. The four white papers also only cover rainfall. I could not find anything published on the hydraulic modeling or the calibration itself.


### Coverage

HCFCD organizes everything by watershed and lists 22 of them plus a countywide category. That is the closest match to bayou segments of the three. MAAPnext also models riverine, urban and coastal flooding including storm surge. Urban flooding, meaning street flooding from drainage that backs up, is mapped by neither federal source, and in Houston it causes a lot of damage. But the terrain and land use inputs are both single snapshots from 2018. What comes out is a model of how flooding works under current conditions, not a twenty year record of what actually happened. Gauge history goes in only as calibration and cannot be pulled back out by year. So it does not meet the twenty year requirement either.


### Maintenance

HCFCD is the most active agency of the three. News posts through August 2026, construction going on in multiple watersheds, a 2018 Bond Program dashboard, a service request line at 346-286-4197, and two contacts split by topic: MAAPnext@hcfcd.hctx.net for project questions and FEMA channels for official map questions. They publish where the maps are in the process: MAAPnext draft, then FEMA review, then Preliminary FIRMs, then a public review and appeal period, then effective. Right now it is at the first step. Source: [<u>maapnext.org</u>](https://www.maapnext.org/).


### These three sources are connected

Running provenance on all three turned up something none of the three websites tells you. These sources are not independent. HCFCD runs the Flood Warning System gauges and calibrates MAAPnext against its own gauge data. MAAPnext then goes to FEMA, which the MAAPnext site states directly. The same thing happened before: HCFCD ran the Tropical Storm Allison Recovery Project and that produced the FEMA maps adopted for Harris County in 2007, which is the 6/18/2007 panel sampled above. Then it comes back around, because HCFCD's own Flood Education Mapping Tool displays that FEMA 2007 map. FEMA's map viewer also uses USGS imagery underneath.

So a cross-check of FEMA against HCFCD would prove nothing, because one came from the other. Verifying this data would take a fourth source outside the loop. None of the three landing pages shows this. It surfaced only through the provenance check.


### What could go wrong with each one


### USGS

Ranking twelve segments off gauge points means scoring whole bayous from four or five spots, with everything in between invisible. Discharge is calculated from rating curves and flagged provisional, so a figure published in a bond document could be revised later. Four gauges stopped on the same day with high readings, and if that is what happens during high water then the record is weakest exactly where it is needed most. Texas gauges also report against two different datums, NAVD 1988 and NGVD 1929, and comparing across those without converting is about a foot off.


### FEMA

Permission is unclear, since the reuse policy does not obviously cover map data, and finding that out after publishing a bond plan would be bad. Panels from 2007, 2017 and 2019 use different terrain data and methods, so part of the ranking would just reflect which area got studied most recently. Two official downloads for the same address give different answers, and grabbing the static panel instead of the FIRMette quietly loses up to 68 amendments. And these maps are built to price insurance and regulate building. They model a 1 percent annual chance event, not where water actually went.


### HCFCD and MAAPnext

They say I cannot use it. The draft maps state they cannot be used for insurance or regulatory decisions. A published capital plan is an official decision. Using them anyway would be hard to defend if somebody pushed back.

No rights granted. All rights reserved, nothing stated about use, and a clause against getting materials by means not intentionally provided. Downloading in bulk for analysis is not clearly allowed.

Nobody outside has checked it yet. The validation is self reported and FEMA's review has not happened. If I built on the draft and the preliminary maps come out different, I redo the whole thing.

Wrong time basis. 2018 terrain and land use gives me a current conditions model, not the twenty years of history I said I needed.


### My recommendation

**I would go with FEMA's Flood Map Service Center, with conditions. Not because it is the best data here. It is not.**

It is the only one of the three that can actually be used for a published capital plan right now. The FIRM is the legally effective floodplain map. It is what the county's 35 floodplain administrators regulate against, it is what anyone reviewing a bond document would expect to see cited, and it is federal content that at least has a reuse policy written down somewhere. The problems above are real but manageable. I would publish the effective date of every panel next to each segment so a reader can see where map age might be driving the result, and specify the FIRMette product instead of the static panel so the amendments are included.

Two conditions come with that. First, get written confirmation from FEMA that the reuse policy covers FIRM data products, through the FEMA-FMIX channel. That is the one legal question I could not answer and it is cheap to ask. Second, disclose every panel effective date, because ranking across 2007, 2017 and 2019 is not a fair comparison and presenting it as one would be dishonest.

That is not the end of it though. MAAPnext is the study this district should actually be planning around, and it is in FEMA's review queue now. Since the agency doing the deciding here is HCFCD itself, the right way to get that data is internally, by requesting it through the MAAPnext program, not by pulling a draft map off a public website that says not to. So: build this capital cycle on the effective FIRMs, and revisit once the preliminary maps issue and the appeal period closes.


### Why I rejected USGS

Not on trust and not on licensing. USGS was the best of the three on both. Clear public domain terms, the most complete explanation of where the data comes from, a network that is actually running, with 44 of 46 Harris County locations reporting on the review date, and a real support desk with posted hours. I rejected it on coverage. It measures water height and flow at gauge points and publishes no flood extent at all, and the task needs extent by segment. Only 23 of 44 Harris County locations hit the twenty year mark. It is a good repository that measures the wrong thing for this task, and no amount of cleaning would fix that.


### Why I rejected HCFCD and MAAPnext

This was the harder call, because MAAPnext is the best data in the comparison. Right unit, most detailed methodology, real holdout validation, 2018 LiDAR at three foot resolution, and it covers urban and coastal flooding that neither federal source maps. I rejected it on permission. The maps are draft and HCFCD says in plain language they cannot be used for regulatory decisions. The terms grant no rights, reserve all rights, and restrict how the data may be obtained. It also lacks twenty years of history, since the model reflects 2018 conditions. The best dataset in the comparison is the one that cannot be used, and the license check is what caught it.


### Counts, and what I could not figure out


### What I sampled

USGS: 44 Harris County discharge locations under the last 120 days filter, 46 under all possible years. 23 of 44 met the twenty year threshold. 9 of 44 had stale readings, and 4 of those shared one stop date.

FEMA: 3 Harris County locations searched, 3 panels returned. Changes on each panel: 68, 13 and 5.

HCFCD: 4 published white papers, all on rainfall. 22 named watersheds. 35 floodplain administrators countywide.


### Something I expected that turned out wrong

Before running the all possible years filter, I expected it to show a large retired gauge network and a lot of Harris County coverage that was historical only. It did not. The county returned 46 all years against 44 recent, a difference of 2, about 4 percent. Statewide it was 681 against 600, about 12 percent. Harris County's network is almost all still running. The expectation was wrong and the real numbers are above.


### What I could not determine

Whether FEMA's reuse policy covers FIRM data products at all. Their policy is about website content and the only exception they name is photos and graphics. This is the most important thing I could not answer, and I carried it into my recommendation as something to check before publishing instead of guessing.

Whether Texas public information law overrides HCFCD's all rights reserved claim, since they are a Texas government agency and not a private company. That is a legal question and belongs with counsel rather than guesswork.

Which agency actually collects each Harris County USGS gauge. USGS says every location records the responsible collecting agency, but I did not open the individual location pages, so the overlap with HCFCD's own Flood Warning System gauges is unknown.

Which bayou each of the three FEMA panels covers. I did not verify the panel boundaries on the map. Two of the three searches used bayou names instead of street addresses, so the site chose the point, and a different point on the same bayou might return a different panel.

Whether any of the support channels actually respond. I did not send a request to USGS, FEMA or HCFCD. Posted hours and email addresses are not the same as an actual reply, so this reports only what is published.

How the MAAPnext hydraulic modeling and calibration were done in detail. The four white papers only cover rainfall inputs. I could not find anything published on the 1D and 2D modeling or the calibration procedure itself, so the calibration description above comes from their FAQ answer rather than a technical document.
