# Codebook: 2026 US midterm candidate ads (Meta)

Version 2 (draft). Based on the Comparative Agendas Project (CAP) major topics,
adjusted after a BERTopic clustering of 40,598 unique ad messages and a reading of
a random sample of 300 ads.

## Topics (multi-label)

Label **every** topic the ad substantially discusses. "Substantially" means the ad makes
at least one claim, promise, record statement or criticism about the topic. A passing word
is not enough.

| Key | Definition (also the model description) | Typical evidence |
|---|---|---|
| economy | the economy, jobs, wages, small businesses or the cost of living | "lower costs", groceries, good-paying jobs, small business |
| taxes | tax cuts, tax increases, property taxes or sales taxes | property tax relief, grocery tax, "no tax on tips" |
| healthcare | healthcare, health insurance, hospitals, Medicaid, Medicare or prescription drugs | rural hospitals, insurance costs, drug prices |
| social_welfare | Social Security, retirement, pensions, child care, paid leave or benefits such as food assistance | protecting Social Security, child tax credit, paid leave |
| education | schools, teachers, school choice, universities or tuition | school funding, vouchers, regents and tuition |
| housing | housing, rent, homeownership or homelessness | affordable housing, evictions, zoning |
| crime | crime, policing, public safety, drugs or child safety | backing police, cashless bail, trafficking |
| immigration | immigration, the border or immigration enforcement | border security, ICE |
| abortion | abortion, reproductive rights, birth control or IVF | abortion bans, Planned Parenthood |
| guns | guns, gun rights or gun violence | gun violence, Second Amendment |
| civil_rights_culture | LGBTQ rights, transgender issues, parental rights, religious freedom, book bans or other civil-rights issues | girls' sports, pronouns, book bans, LGBTQ endorsements |
| energy | energy production, electricity, utility bills or fuel and gas prices | utility rates, Alaska gas line, price at the pump |
| environment | the environment, climate, clean water, pollution or public lands | clean water, landfill, Great Salt Lake, public lands |
| technology | data centres, artificial intelligence, big tech or online privacy | data centres raising power bills, AI |
| agriculture | farmers, farmland, crops, livestock or agricultural policy | farmland purchases, Farm Bureau, agriculture commissioner |
| infrastructure | roads, transport, water systems, broadband or funding for local public projects | wastewater upgrades, traffic, secured project funding |
| foreign_policy | war, foreign policy, tariffs or international trade | war in Iran, tariffs, foreign aid |
| military_veterans | the military, veterans or national security | veterans' services, military service |
| democracy | voting rights, election rules, redistricting or election integrity | vote-by-mail, redistricting, election denial |
| governance | government ethics, corruption, transparency, accountability or wasteful government spending | stock trading by legislators, PAC money, term limits, audits |
| none_issue | no specific policy issue | biography, greetings, events, voting reminders, poll updates |

### Topic rules

1. **none_issue is exclusive.** Use it only when no other topic applies; never combine it.
2. **Cost of living:** general prices go to `economy`. A specific tax goes to `taxes`.
   Utility or fuel prices go to `energy` (add `economy` if the ad also talks about prices generally).
3. **Data centres:** always `technology`; add `energy` if power bills are mentioned and
   `environment` if water use is mentioned.
4. **Funding secured for a project** (e.g. "secured $4 million for wastewater upgrades"):
   `infrastructure`, plus the topic of the project if it is a different one (e.g. a police station is also `crime`).
5. **Endorsements:** an endorsement by an issue group (police union, teachers, Planned Parenthood)
   counts towards that topic only if the ad itself says something about the issue.
   "Proud to be endorsed by the FOP" alone is `none_issue`.
6. **Party and personality:** references to parties, Trump, "MAGA", "one-party rule" or "the
   billionaire opponent" without a policy claim are `none_issue`.
7. **Judicial ads:** experience and qualifications are `none_issue`; "tough on crime" or
   "keep our community safe" counts as `crime`.
8. **Local candidates:** generic "make our city better" is `none_issue`. A concrete local
   service (fire coverage, streetlights, parks) counts as `infrastructure` or `crime` as appropriate.
9. **Spanish-language ads:** code topics the same way, and note `spanish` in the note column.
10. **Removed ads** ("This content was removed because it didn't follow our Advertising Standards"):
    exclude from analysis.

## Purposes (multi-label)

| Key | Definition | Typical evidence |
|---|---|---|
| promote | promoting a candidate: record, biography, character, endorsements or campaign | "I delivered", "proud to be endorsed", life story |
| attack | criticising or attacking an opponent, without promoting the sponsor's candidate | "X voted to...", "Don't be fooled by X" |
| contrast | comparing the sponsor's candidate with an opponent | "X did this; I will do that" |
| mobilise | urging people to vote, or giving dates, places or ways to vote | early voting dates, "make a plan to vote" |
| engage | inviting people to events, to volunteer, to canvass or to request yard signs | town halls, rallies, "request a yard sign" |
| fundraise | asking for donations or money | "chip in $5", "rush a donation", donor walls |

### Purpose rules

1. **attack vs contrast:** if the ad both criticises an opponent and promotes its own candidate,
   use `contrast`, not `attack`.
2. **Poll updates** ("we're TIED") usually lead to a donation ask: label `fundraise` if money is asked for.
3. **Yard signs:** asking people to put up a sign is `engage`; asking them to pay for signs is also `fundraise`.
4. **Default:** if nothing else applies, use `promote`.
