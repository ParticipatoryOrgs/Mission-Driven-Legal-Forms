# Holding a Mission: Money, Numbers, Procedure and Pressure

*How mission-driven legal forms protect, or fail to protect, the purpose they were chosen for.*

**Published in the [ParticipatoryOrgs community](https://github.com/ParticipatoryOrgs/ParticipatoryOrgs-Community), December 24, 2026.** Comments welcome as [issues](https://github.com/ParticipatoryOrgs/Mission-Driven-Legal-Forms/issues).

> This repository, and its contents, including any documents, commentary, or any other information therein (the "**Contents**"), are not legal advice nor a substitute for an attorney. The Contents are provided solely for research and informational purposes. Please consult an attorney prior to engaging in any transactions that use or are based on the Contents.

When we incorporated Rebooting the Web of Trust, the workshop series I founded, we argued over which kind of nonprofit it should be. A membership nonprofit was the obvious fit for a community of practice, and we rejected it: if members elect the board, then whoever recruits the most members controls the organization, and I believed I had seen organizations take over member-governed bodies that way. A charity was the other obvious fit, and we rejected that too, as too much work to administer and, we believed, barred from talking about legislation. We ended as a 501(c)(4) social welfare organization, which the IRS recognized in 2021.[^RWOT]

One of those two reasons was wrong. A 501(c)(3) charity may lobby, so long as lobbying is not "a substantial part of its activities"; what it may never do is intervene in a political campaign.[^IRSLobby] The (c)(4) remained the better fit for a group that expected to speak to legislators often, since a social welfare organization "may further its exempt purposes through lobbying as its primary activity without jeopardizing its exempt status".[^IRS501c4] But the mistaken reason was the less interesting one. The other, the fear of a takeover by membership, has stayed with me through a decade of watching open source foundations, standards bodies, cooperatives and decentralized organizations pick their legal forms, and it is the question this essay tries to answer: what does a legal form actually do to hold a mission, and what doesn't it do?

## Four questions for a form

Every form a group can choose answers four questions about its mission, whether or not the founders ask them. What binds the mission: a purpose clause, a statute, a tax category, a trust instrument, a smart contract? Who can change it? What money can the form take in, and on what terms? And what protects the mission from being taken over by people who do not share it?

The first three get most of the attention. Founders compare tax treatment and grant eligibility, and lawyers draft purpose clauses. The fourth is usually answered by default, in bylaw provisions nobody reads until a dispute, and it is where missions are actually lost. Looking across the forms in use today, from the benefit corporation to the Wyoming DUNA, I've come to a working thesis:

*A mission is captured wherever control is cheap to take, whether by money, by numbers, by procedure or by pressure on the people who hold it; a form protects its mission by how expensive it makes each of those routes, priced for the people who must defend it and not only on paper; and because no single form also opens the door to nonprofit money, the missions that last pair a mission-holding nonprofit with a separate operating entity.*

The law in what follows is United States law: the corporation codes of Delaware and California, the two states whose nonprofit rules I read closely, and Wyoming's newer forms. Other countries price these routes differently, and groups that span many of them face the harder problem of being something no single jurisdiction has a name for. Near the end, I compare a few of them.

## Capture by money

The plainest route is to buy control. A benefit corporation states a public benefit in its charter, and Delaware lets that benefit be "artistic, charitable, cultural, economic, educational, environmental, literary, medical, religious, scientific or technological".[^DelBenefit] Most states now offer the form in some version.[^Grunin] Nothing in it stops someone from buying the shares, and whoever holds the votes holds the charter that states the benefit. A limited liability company with a benefit clause in its articles is in the same position wherever its membership interests can be transferred.

Some organizations sell control on purpose. The Linux Foundation is a 501(c)(6) business league whose bylaws attach board seats to dues: "Each Platinum Member shall individually have the right to appoint a single director," while Gold and Silver members elect directors by class.[^LFBylaws] That is a sound design for a body whose mission is to serve the companies that fund it. It would be a poor one for any mission that might someday conflict with those companies.

The thing bought need not be a vote at all. The volunteers who ran the Freenode chat network governed a community they did not own: the network belonged to a private company, Freenode Limited, which changed hands in 2017, and in May 2021 its owner asserted control and roughly 700 of the community's channels were seized.[^Freenode] Freenode's governance had no vote to capture, because the entity itself was for sale.

The defences against money are structural. Since 2022 the Patagonia Purpose Trust has owned "all the voting stock of the company (two percent of the total stock)", and the Holdfast Collective, a 501(c)(4), has owned the nonvoting 98 percent, so control cannot be sold while the trust holds it.[^Patagonia] Protocol Guild, which funds the maintainers of Ethereum's base protocol, puts donations into "immutable vesting contracts" that "cannot be stopped or otherwise redirected during the vest by anyone".[^PGChain] Neither defence comes from choosing a form off a state's menu. Each is a structure built to close the money route.

## Capture by numbers

Rebooting the Web of Trust's fear belongs here. A membership organization that admits anyone who pays dues or signs up can be packed, and default rules make packing cheap. Under Delaware law, unless the certificate or bylaws say otherwise, "One-third of the members of such corporation shall constitute a quorum," and the members act by a majority of those present.[^Del215] California sets the same one-third quorum and lets members act by a majority of the voting power "represented at the meeting, entitled to vote, and voting".[^Cal5512] At the minimum attendance those rules allow, a bloc of just over a sixth of the members carries a vote. In Delaware, members also hold the power to remove directors.[^Del141]

One defence is to gate who becomes a member. The Apache Software Foundation is a Delaware membership corporation, and a new member "must be nominated by a current member" and is admitted "only by a majority vote of the existing members".[^ASFBylaws] Membership comes by election on merit and cannot be bought. Protocol Guild admits contributors who have worked "continuously for at least 6 months ahead of inclusion," proposed by an existing member and confirmed by rough consensus.[^PGMembers] The Open Finance Consortium, the 501(c)(6) that now owns the Open Collective platform, takes as its members the fiscal hosts that depend on that platform, so membership is bounded by dependency, though I found no formal admission rule.[^OFiCo] Merit, tenure and dependency are three different gates, and all three make membership expensive to acquire by anyone who does not already share the work.

Newer forms leave this route as open as the old ones do. Wyoming's decentralized unincorporated nonprofit association, enacted in 2024, requires "at least one hundred (100) members" and makes the association "a legal entity separate from its members", which gives a large online community a liability shield without a formation filing.[^WyDUNA] Whether its membership can be packed depends entirely on the governing principles the members adopt. The same is true of the unincorporated nonprofit association, which in Wyoming needs only "two (2) or more members joined by mutual consent for a common, nonprofit purpose".[^WyUNA]

A form sometimes proposed for its strength is the private religious association. Its real protection is against courts: civil courts accept the decisions of a hierarchical church's highest tribunals "on matters of discipline, faith, internal organization, or ecclesiastical rule, custom, or law".[^Milivojevich] That shields a mission from capture by litigation, and does nothing about numbers. Nothing in the form gates admission, and its liability protection, where it has any, comes from the same court rulings, unincorporated association statutes or incorporation that any other group would use, not from its religious character. A separate appendix, on the private ecclesiastical voluntary membership association, examines the claims made for the form one by one.

## Capture by procedure

The third route needs neither money nor a crowd. A small board can change hands by its own rules, and most small groups have small boards.

Take a nonprofit corporation with three directors, one of them the chair, running on default rules. In Delaware, "A majority of the total number of directors shall constitute a quorum," and the act of the board is "the vote of the majority of the directors present at a meeting at which a quorum is present".[^Del141] California's rule for a public benefit corporation is the same, and its bylaws "may not provide that a lesser vote than a majority of the directors present" suffices.[^Cal5211] The chair votes: no statute in either state bars it, and Robert's Rules of Order says that in "a small board (where there are not more than about a dozen board members present)" the presiding officer may vote "as fully as any other member".[^RONR] Abstaining does not help a dissenter either. Robert's Rules alone would let abstentions have "absolutely no effect on the outcome", but when the rule requires a majority of those present, "an abstention will have the same effect as a 'no' vote",[^RONR] and both statutes count the directors present. So two directors who agree are the board, and two who disagree are not.

What can two who agree do? In California, by default, they can call a meeting themselves, since meetings "may be called by the chair of the board or the president or any vice president or the secretary or any two directors"; they must give the chair four days' notice by mail or 48 hours in person.[^Cal5211] They can remove the chair as an officer, because officers "serve at the pleasure of the board".[^Cal5213] In a California public benefit corporation with no members, which is what such a corporation becomes when its articles and bylaws provide for none,[^Cal5310] they can remove the third director outright: "In a corporation with no members, the removal is approved by a majority of the directors then in office".[^Cal5222] And they can fill the empty seat, since the rule reserving such vacancies to the members does not apply to a memberless corporation.[^Cal5224] Delaware routes director removal through the members instead, but two directors can still fill a vacancy, which "may be filled by a majority of the directors then in office, although less than a quorum".[^Del223]

The irony for Rebooting the Web of Trust's reasoning is plain. Rejecting voting members closes the numbers route and, in California, opens the procedure route wider: the board becomes self-perpetuating, and a majority of it can remove the rest.

Staggered terms are often offered as the defence. Delaware lets a board be divided "into 1, 2 or 3 classes", and California's articles or bylaws "may provide for staggering the terms of directors".[^Del141][^Cal5220] Staggering is state corporate law, open to a charity as much as to any other nonprofit; the tax category has nothing to say about it.[^IRC501] It slows capture by election, but it does nothing against two directors who remove a third. Better defences put part of the board beyond the board's reach. California lets the articles or bylaws give an outside designator the right to name directors, and a designated director can then be removed by the board only "with the written consent of the designator of that director".[^Cal5222] The IETF's administrative company works that way in spirit: of its directors, three are selected by the IETF's own nominating committee and confirmed by its steering group, one is appointed by the Internet Society, and the Internet Society, its sole member, "may not dissolve the Company without the consent of the Company".[^IETFLLC][^RFC8711]

The procedure route also explains a failure in this survey where nobody was captured at all. Open Collective Foundation was a 501(c)(3) fiscal host for projects that had no entity of their own. When it announced its dissolution, citing growth by "tripling in size without taking the time to establish the appropriate systems and infrastructure to sustain that growth", its "over 600 collectives" were to lose the only legal home they had.[^OCF] A fiscal host is a light way to begin, and a project that relies on one has handed every route to the host's board.

## Capture by pressure

The fourth route takes no seat at all. The people who hold control keep their votes and stop using them as the law allows. I have written about coercion before, in the setting of digital identity, where "coercion arises when systems leave us no real choice",[^CoercionLens] and the same forms of it reach a board.

Dependence is the plainest. A director who knows that the organization's main funder disapproves of a decision, or that its fiscal host can end the relationship, weighs every vote against that knowledge. Nobody needs to buy a seat or pack a meeting when a single source of money can make the cost of a vote clear in advance. A group with one funder has priced this route low, whatever its bylaws say.

Liability is another lever. A volunteer director who can be named personally in a lawsuit can be made to fear one. Both states give a nonprofit the tools to answer that: California's corporations "have power to indemnify any person who was or is a party or is threatened to be made a party to any proceeding" because of their role, if the person acted in good faith, outside suits brought by or for the corporation, over self-dealing or by the Attorney General. They also have "power to purchase and maintain insurance on behalf of any agent of the corporation",[^Cal5238] and Delaware's powers are much the same.[^Del145] California goes further for volunteers. "There shall be no personal liability to a third party for monetary damages on the part of a volunteer director" for a "negligent act or omission" within the director's duties, made in good faith and short of gross negligence, but only if the damages are covered by liability insurance, or the board and the director made "all reasonable efforts in good faith to obtain available liability insurance".[^Cal5239] A board that has not used those powers leaves each director to weigh a threat alone.

Watching is the subtlest. Where I wrote about self-coercion, I put it this way: "The most powerful coercion is the kind that feels like your own idea."[^SelfCoercionLens] A director who knows that every vote, message and expense will be read by someone with power over their work or their reputation starts voting as the watcher would want before anyone asks. No statute reaches that.

Instruments price this route only in part. Indemnification, insurance, more than one source of money, a seat held by an outside designator and a secret ballot for members' elections all make pressure more expensive. None of them reaches a director who has quietly decided that dissent is not worth its cost. That is why pressure belongs among the routes even though no form answers it: a group that has priced money, numbers and procedure can still lose its mission to directors who no longer feel free to keep it.

## The price on paper

Every price so far has been a price on paper. What a route actually costs depends on who has to defend it, and the people who defend a mission rarely stand on equal ground.

Picture a board of seven chosen with care: six directors who live near one another and near the law that governs them, and one who lives abroad, invited for an outside view. That director is involved and attends every meeting, but is not at the core of the work, and the governing law is not their own. Now suppose the chair starts taking advice from counsel the rest of the board has never met. Each rule in the procedure section reads differently from the distant director's seat.

A special meeting in California needs only "48 hours' notice delivered personally or by telephone", or by electronic transmission,[^Cal5211] which is two days across time zones and someone else's working week. A director who "attends the meeting without protesting, prior thereto or at its commencement, the lack of notice" has waived it,[^Cal5211] a rule that protects only the director who knows to say so in the first minute. The designator defence above protects only a director who knows it was written into the bylaws. And a director who relies in good faith on counsel "as to matters which the director believes to be within that person's professional or expert competence" has met the standard of care,[^Cal5231] so the chair with private counsel acts with the law's blessing while the director abroad has nobody to ask.

Distance discounts the other routes too. A director who hears of a funder's displeasure or a threatened suit by message, with nobody nearby to weigh it with, carries that pressure alone. And when the members vote, the director furthest from the meeting is the last to learn that it has been packed.

The law closes some of these gaps, unevenly. California gives every director the "absolute right at any reasonable time to inspect and copy all books, records and documents of every kind".[^Cal6334] Delaware gives a director the right to examine the books "for a purpose reasonably related to the director's position as a director", with its Court of Chancery deciding any dispute,[^Del220] a remedy that assumes a director able to go to court in Delaware. Both states let directors attend by telephone or video and count it as being present.[^Del141][^Cal5211] California lets the articles or bylaws "require the presence of one or more specified directors in order to constitute a quorum",[^Cal5211] within limits that keep a death from stopping the organization, which makes it impossible to hold the meeting a distant director cannot reach. What the statutes leave open, a group can close in its own documents: longer notice than the minimum, counsel retained by the organization for the whole board, and papers sent to every director before every vote.

Asymmetry of knowledge and distance can be designed against. Asymmetry of commitment is harder. A group needs enough committed people with enough common purpose, and with reasons for taking part that hold up when the work gets hard, and that is a different thing from the hundred members a DUNA needs. When commitment rises and falls, or the people differ in country and knowledge, that is where groups break down. I have no easy answer to that, and no form offers one.

## Why no one form is enough

If the routes to capture were the whole story, a group could pick the form that prices them highest and be done. The third question, funding, prevents that.

Ampled, a music platform organized as a multi-stakeholder cooperative, closed in 2023. Its post-mortem is precise about one cost of the form: "As a co-op and technically a for-profit business, Ampled was not eligible for most grants geared towards nonprofits."[^Ampled] A cooperative prices capture by money well, since its members own the asset and there is no separate entity to sell, though it stays open to capture by numbers through whoever it admits. And as Ampled found, it can still be shut out of most grants meant for nonprofits.

The hybrid forms do not close that gap. Wyoming's low-profit limited liability company states in its articles that it "significantly furthers the accomplishment of one (1) or more charitable or educational purposes", language that mirrors the test for a foundation's program-related investment.[^WyL3C] But a foundation can already make a program-related investment in any qualifying business, or a grant to one under expenditure responsibility,[^PRI][^IRC4945] and as the Federal Reserve Bank of Minneapolis put it, "private foundation investments in L3Cs will not have any PRI-related advantage over investment in ordinary LLCs".[^MinnFed] At Blockchain Commons we chose a Wyoming LLC whose articles include a purpose of "creating a material positive impact on society", which a Wyoming LLC may adopt because it "may have any lawful purpose, regardless of whether for profit".[^BCArticles][^Wy104] The clause states the mission and binds the managers to consider it. It does not make a gift tax-deductible or open a grant reserved for nonprofits.

## Pairing

What fills the gap in practice is two entities rather than one hybrid. A nonprofit holds the mission and the gifts; an operating entity beside or beneath it earns revenue, signs contracts and employs people. The Mozilla Corporation is the "wholly owned taxable subsidiary" of the Mozilla Foundation, a 501(c)(3), serving "the non-profit, public benefit goals of its parent".[^Mozilla] The IETF Administration LLC is a disregarded entity whose purpose is limited "exclusively to such charitable, educational literary or scientific purposes as would qualify it for exemption" under 501(c)(3), with the Internet Society as its sole member.[^IETFLLC] The Open Finance Consortium owns a for-profit subsidiary, OFi Technologies LLC; the announcement of that move called it "the only way to protect Open Collective's mission".[^OFiCo] Patagonia turns the shape around: the 501(c)(4) owns most of the operating company but holds no vote in it, and receives as dividends the profits the company does not reinvest.[^Patagonia]

Pairing settles the funding question and moves the capture question rather than settling it. Whoever controls the nonprofit controls the pair. Mozilla's corporation is bound to its mission by ownership alone, so the mission is exactly as safe as the foundation's board is hard to capture. The pairs that look durable are the ones that priced money, numbers and procedure at the top: Patagonia's trust holds all the voting stock, the IETF's mutual-consent terms and community-selected directors make procedure expensive, and the Open Finance Consortium bounds its membership by dependency.

So the form a group chooses matters less than the instruments it writes. The articles, bylaws, operating agreement or trust deed set the price of every route, and they are where a mission is held or lost. That is why I treat the legal wrapper here as a side wall rather than as one more layer of the organization: each route to capture runs through a different part of the group, money through its ownership, numbers through its membership, procedure through its board and pressure through the people themselves, and the same governing documents price all four, though they can only shelter people rather than protect them fully. Whether the wrapper is also a layer in its own right, in groups nested inside larger groups, is a question for other work. A group designing them can test its draft against a question for each route:

- Can anyone buy control, of a vote, a share, a membership interest, or the entity itself?
- Can anyone join, and how small a bloc carries a vote at minimum attendance?
- How many directors does it take to call a meeting, remove another director and fill the seat, and is any seat beyond the board's reach?
- Who could make a director afraid to vote, and does the organization indemnify and insure its directors and draw its money from more than one source?

Then it can ask each question again from the chair of its most distant, least informed director.

## Where the law locks the purpose

Everything above is American, and so is the conclusion that a group's instruments matter more than its form. Looking at a handful of other countries, I found their law doing part of that work by default, and doing it at a different moment.

In both American states the purpose clause can belong to the board alone. A California public benefit corporation with no members may amend its articles by "approval of the board alone", unless they require someone else's approval,[^Cal5812] and a Delaware nonstock corporation's governing body amends its certificate by its own majority unless the certificate gives the members a vote.[^Del242] Neither state requires the Attorney General's consent. What California guards, for a corporation organized solely for charitable purposes, is the money already given: an amendment "does not, of itself, abrogate" the trust under which the corporation holds its property,[^Cal5820] and a hospital that wanted to turn its assets to clinics was told it "may abandon the operation of a hospital and lose those assets to the successor distributees ..., but it cannot do both".[^QueenOfAngels] That guard works by lawsuit after the change, brought by the Attorney General or by a director.[^Cal5142] Delaware's Court of Chancery has called the power to enforce a charitable trust the Attorney General's alone.[^Wier] The checks that come before a change sit at the exits, and nearly all are California's: notice before a sale of substantially all the assets, and the Attorney General's waiver or a court's decree before assets leave on dissolution.[^Cal5913][^Cal6716]

Elsewhere the guard sits on the purpose itself, and before the change. An English charitable company or charitable incorporated organisation may alter its purposes only with "the prior written consent of the Commission".[^Charities226] A Swiss association cannot force a member "to accept a change in the objects of the association", and in Germany, unless the statutes say otherwise, changing an association's purpose takes every member's consent.[^ZGB][^BGB] A Swiss foundation's purpose is changed only by a public authority, at the founder's request if the charter reserved that right and ten years have passed, or where it has "plainly become estranged from the founder's intentions";[^ZGB] a Dutch foundation's board cannot amend its articles unless they allow it, and otherwise only a court can.[^BW2]

These locks leave the board open. A UK company removes any director by ordinary resolution, and a Swiss or German association can by default dismiss its board at will,[^CA2006][^ZGB][^BGB] so numbers and procedure still buy the seats; where the purpose is locked, they do not buy the mission. Money meets asset locks with teeth: when a German tax-privileged body changes its statutes so that its assets are no longer locked to the purpose, the lock counts as insufficient from the start, and its last ten years of taxes can be reassessed.[^AO61] How these countries price pressure I have not compared.

A group that wants to begin transnational, defined by its own agreements and using each country's forms as bridges, finds no form built for exactly that in what I read; the nearest, Belgium's international association, is built for international purposes but needs a Belgian seat and a royal decree.[^AISBL] The only treaty in force I found that carries an association's personality across borders binds twelve European states. It covers only a non-profit of international utility, established under the law of one of its states, active in at least two states, with its statutory office and central management in the treaty's states, and it lets each state impose restrictions "required by essential public interest".[^ETS124] In the host-state rules I read, a foreign body registers from its home country's registration, as a branch or a local subsidiary,[^Bridges] so the real choice is the home, and its rules become the mission's first defence. On what I found, a Swiss association, or a foundation in Switzerland, Liechtenstein or the Netherlands, holds a purpose more firmly by default than any American form in this essay, usually at the price of a supervisor or a court in the loop.[^PGR] The four questions travel unchanged; what changes is how many of the answers the law gives for free.

## An invitation

These findings come from one pass through statutes, filings and the published records of a dozen organizations, and the evidence for capture by numbers in particular is thinner than I would like. I found bodies that gate their membership, but not a well-documented case of an open membership packed to vote out a mission, though I believe I have seen it. If you have, or if you have watched a small board flip by procedure or a director go quiet under pressure, I want to hear about it, and so will the next group that sits down to choose its form.

## Sources

[^RWOT]: ProPublica, "Rebooting The Web Of Trust Inc", Nonprofit Explorer (from IRS data), https://projects.propublica.org/nonprofits/organizations/842890802.

[^IRSLobby]: Internal Revenue Service, "Lobbying", https://www.irs.gov/charities-non-profits/lobbying.

[^IRS501c4]: Internal Revenue Service, "Social welfare organizations", https://www.irs.gov/charities-non-profits/other-non-profits/social-welfare-organizations.

[^DelBenefit]: 8 Del. C. § 362, https://delcode.delaware.gov/title8/c001/sc15/index.html.

[^Grunin]: Grunin Center for Law and Social Entrepreneurship, New York University School of Law, *The State of Social Enterprise and the Law, 2025-2026*, https://www.law.nyu.edu/sites/default/files/2026-08/2025-2026-Grunin-Tepper-Report.pdf.

[^LFBylaws]: The Linux Foundation, Bylaws, https://www.linuxfoundation.org/legal/bylaws.

[^Freenode]: "Turmoil at the freenode IRC network", LWN.net, 2021-05-26, https://lwn.net/Articles/857140/; "Freenode", Wikipedia, https://en.wikipedia.org/wiki/Freenode.

[^Patagonia]: Patagonia, "Patagonia's Next Chapter: Earth is Now Our Only Shareholder", 2022-09-14, https://www.patagoniaworks.com/press/2022/9/14/patagonias-next-chapter-earth-is-now-our-only-shareholder.

[^PGChain]: Protocol Guild, "Onchain architecture", https://protocol-guild.readthedocs.io/en/latest/02-onchain-architecture.html.

[^Del215]: 8 Del. C. § 215, https://delcode.delaware.gov/title8/c001/sc07/index.html.

[^Cal5512]: Cal. Corp. Code § 5512, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5512.

[^Del141]: 8 Del. C. § 141 (subsections (b), (d), (i) and (k)), https://delcode.delaware.gov/title8/c001/sc04/index.html.

[^ASFBylaws]: The Apache Software Foundation, Bylaws, § 4.1, https://www.apache.org/foundation/bylaws.html.

[^PGMembers]: Protocol Guild, "Membership", https://protocol-guild.readthedocs.io/en/latest/01-membership.html.

[^OFiCo]: Open Collective, "The Open Collective platform is moving to a community-governed non-profit", 2024-10-11, https://blog.opencollective.com/the-open-collective-platform-is-moving-to-a-community-governed-non-profit.

[^WyDUNA]: Wyoming Decentralized Unincorporated Nonprofit Association Act, W.S. 17-32-102 and 17-32-107, enacted by 2024 Senate Enrolled Act No. 23, https://www.wyoleg.gov/2024/Enroll/SF0050.pdf.

[^WyUNA]: W.S. 17-22-102(a)(ii), Wyoming Statutes Title 17, https://wyoleg.gov/statutes/compress/title17.pdf.

[^Milivojevich]: *Serbian Eastern Orthodox Diocese v. Milivojevich*, 426 U.S. 696 (1976), https://www.law.cornell.edu/supremecourt/text/426/696.

[^Cal5211]: Cal. Corp. Code § 5211, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5211.

[^RONR]: Robert's Rules of Order, "Frequently Asked Questions", citing *Robert's Rules of Order Newly Revised*, 12th ed., 44:1-13, https://robertsrules.com/frequently-asked-questions/.

[^Cal5213]: Cal. Corp. Code § 5213(b), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5213.

[^Cal5310]: Cal. Corp. Code § 5310, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5310.

[^Cal5222]: Cal. Corp. Code § 5222 (subsections (a)(3) and (f)), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5222.

[^Cal5224]: Cal. Corp. Code § 5224(a), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5224.

[^Del223]: 8 Del. C. § 223(a)(1), https://delcode.delaware.gov/title8/c001/sc07/index.html.

[^Cal5220]: Cal. Corp. Code § 5220(a), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5220.

[^IRC501]: 26 U.S.C. § 501, https://www.law.cornell.edu/uscode/text/26/501.

[^IETFLLC]: IETF Administration LLC, Limited Liability Company Agreement, §§ 4(a) and 13(a), https://ietf.org/media/documents/IETF-LLC-Agreement.pdf.

[^RFC8711]: B. Haberman, J. Hall and J. Livingood, *Structure of the IETF Administrative Support Activity, Version 2.0*, RFC 8711, § 6.1, https://www.rfc-editor.org/rfc/rfc8711.html.

[^OCF]: Open Collective Foundation, "ANNOUNCEMENT: Open Collective Foundation Dissolving Effective 12/31/2024", 2024-02-28, https://opencollective.com/foundation/updates/announcement-we-are-dissolving-open-collective-foundation-at-the-end-of-this-year.

[^CoercionLens]: Christopher Allen, "Coercion Resistance Lens", Revisiting Self-Sovereign Identity, draft v0.2.01, 2025-11-24, https://revisitingssi.com/lenses/briefs/coercion-resistance/.

[^Cal5238]: Cal. Corp. Code § 5238 (subsections (b) and (i)), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5238.

[^Del145]: 8 Del. C. § 145 (subsections (a) and (g)), https://delcode.delaware.gov/title8/c001/sc04/index.html.

[^Cal5239]: Cal. Corp. Code § 5239(a), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5239.

[^SelfCoercionLens]: Christopher Allen, "Self-Coercion Lens", Revisiting Self-Sovereign Identity, draft v0.2.01, 2025-11-24, https://revisitingssi.com/lenses/briefs/self-coercion/.

[^Cal5231]: Cal. Corp. Code § 5231(b)(2), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5231.

[^Cal6334]: Cal. Corp. Code § 6334, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=6334.

[^Del220]: 8 Del. C. § 220(d), applied to nonstock corporations by § 114, https://delcode.delaware.gov/title8/c001/sc07/index.html.

[^Ampled]: Platform Cooperativism Consortium, "Post-Mortem for Ampled", https://platform.coop/blog/post-mortem-for-ampled/.

[^WyL3C]: W.S. 17-29-102(a)(ix), Wyoming Statutes Title 17, https://wyoleg.gov/statutes/compress/title17.pdf.

[^PRI]: 26 C.F.R. § 53.4944-3, https://www.law.cornell.edu/cfr/text/26/53.4944-3.

[^IRC4945]: 26 U.S.C. § 4945(d)(4) and (h), https://www.law.cornell.edu/uscode/text/26/4945.

[^MinnFed]: Federal Reserve Bank of Minneapolis, "When the law is understood, L3C no", 2009-11-01, https://www.minneapolisfed.org/article/2009/when-the-law-is-understood-l3c-no.

[^BCArticles]: Blockchain Commons LLC, Articles of Organization, republished at https://github.com/BlockchainCommons/BlockchainCommonsLLC.

[^Wy104]: W.S. 17-29-104(b), Wyoming Statutes Title 17, https://wyoleg.gov/statutes/compress/title17.pdf.

[^Mozilla]: Mozilla, "Mozilla Corporation", https://www.mozilla.org/en-US/foundation/moco/; "Organizations", https://www.mozilla.org/en-US/about/governance/organizations/.

[^Cal5812]: Cal. Corp. Code § 5812(b)(3), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5812.

[^Del242]: 8 Del. C. § 242(b)(3), https://delcode.delaware.gov/title8/c001/sc08/index.html.

[^Cal5820]: Cal. Corp. Code § 5820(a), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5820.

[^QueenOfAngels]: *Queen of Angels Hospital v. Younger*, 66 Cal. App. 3d 359 (1977), https://static.case.law/cal-app-3d/66/cases/0359-01.json.

[^Cal5142]: Cal. Corp. Code § 5142(a), https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5142.

[^Wier]: *Wier v. Howard Hughes Medical Institute*, 407 A.2d 1051 (Del. Ch. 1979), https://static.case.law/a2d/407/cases/1051-01.json.

[^Cal5913]: Cal. Corp. Code § 5913, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=5913.

[^Cal6716]: Cal. Corp. Code § 6716, https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CORP&sectionNum=6716.

[^Charities226]: Charities Act 2011, ss.198 and 226, https://www.legislation.gov.uk/ukpga/2011/25/section/198, https://www.legislation.gov.uk/ukpga/2011/25/section/226.

[^ZGB]: Swiss Civil Code, Arts. 65, 74, 86 and 86a, English text (for information only, without legal force), https://www.fedlex.admin.ch/eli/cc/24/233_245_233/en.

[^BGB]: Bürgerliches Gesetzbuch §§ 27, 33 and 40, https://www.gesetze-im-internet.de/bgb/__27.html, https://www.gesetze-im-internet.de/bgb/__33.html, https://www.gesetze-im-internet.de/bgb/__40.html.

[^BW2]: Burgerlijk Wetboek Book 2, arts. 2:293 and 2:294, https://wetten.overheid.nl/BWBR0003045/; official consolidated XML, https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0003045/2026-07-01_0/xml/BWBR0003045_2026-07-01_0.xml.

[^CA2006]: Companies Act 2006, s.168, https://www.legislation.gov.uk/ukpga/2006/46/section/168.

[^AO61]: Abgabenordnung § 61(3), https://www.gesetze-im-internet.de/ao_1977/__61.html.

[^PGR]: Liechtenstein Persons and Companies Act (PGR) Art. 552 §§ 29-31, https://www.gesetze.li/konso/pdf/1926004000?version=136; Swiss Civil Code Art. 84 (as [^ZGB]); Burgerlijk Wetboek art. 2:294 (as [^BW2]).

[^AISBL]: Belgian Code of Companies and Associations, Arts. 2:146 and 10:1, as compiled by the Institute of Company Auditors, https://ibr-ire.be/docs/default-source/fr/Documents/actualites/nouveau-CSA/Nouveau-CSA-compilation-textes.pdf.

[^ETS124]: Council of Europe, European Convention on the Recognition of the Legal Personality of International Non-Governmental Organisations (ETS No. 124), Arts. 1 and 2, https://hrlibrary.umn.edu/euro/ets124.html; parties from https://treatydatabase.overheid.nl/en/Treaty/Details/000320_p.

[^Bridges]: International Center for Not-for-Profit Law, Somaliland registration form for international NGOs, https://www.icnl.org/research/library/somalia_ingoform/; Netherlands government business portal, "Setting up a Dutch branch office or subsidiary", https://business.gov.nl/running-your-business/international-business/doing-business-with-the-netherlands/setting-up-a-dutch-branch-office-or-subsidiary/.
