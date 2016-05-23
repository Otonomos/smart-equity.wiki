**Important note to reviewers: this document is provided "AS IS" for prospective DAO Token Holders to review. All smart contracts and DAOs addresses, if present, are placeholders only. This proposal should in no way be construed as legal advice.**


##  A. SUMMARY

In this proposal to The DAO, we examine how DAO Token Holders (“DTH”) could achieve the same level of legal safeguards as real-world investors when it allocates Ether to both pure digital unincorporated projects and real-world incorporated ventures (we refer to “online” and “offline” proposals respectively).

We start with an outline of the legal analysis as it relates to the DAO token sale.  We conclude that, irrespective of whether The DAO seeks to fund online or offline proposals, it will be legally stillborn if its token sale is not conducted within existing securities laws. In addition, we identify the authors of The DAO's smart contract as the actors most at risk from securities laws enforcement. We therefore advocate interposing a DAO sponsoring platform under whose regulatory umbrella token sale can be legitimately conducted, and make some suggestions as to potential jurisdictions for such platform.

We then move on the a legal analysis of the position of the DTH themselves.  Here, we introduced the concept of the “smart synthetic contract (“SSC”) — the code of wich we provide — which is meant to synthetically replicate the carry Venture Capital (“VC”)-type investors receive from their portfolio companies (“portcos”). This SSC has the double function of (1) acting as a trustless budget management tool to administer the Ether allocted per project, and (2) safeguard that DTH receive dividends and sales proceed when a project exits pro rata their contributions to the project.

We aimed to engineer this both legally and technologically such that there is no requirement for the DTH to become shareholders or members in a legal entity (hence: “synthetic equity”). This in turn avoids the need for the DAO to become some form of body corporate in its own right. Key to our solution is the notion of a “trustless” trust structure: in the same way that the blockchain allows for trustless transactions, we introduce a smart contract-based governance protocol for the appointment, dismissal, and overall investment mandate of a real-world trustee who acts on behalf of the DTH as beneficiaries of a decentralised trust.

Finally, we outline the scope of the project Otonomos would wish to undertake on behalf of the DTH to legally fortity our solution and further develop its code repository, eating our own cake by making our budget for the projects subject to the smart contract checks and balances of the SESC.

## B. INTRODUCTION

The recent token sale in The DAO has received unprecedented levels of attention, not only from the crypto-community but also in more mainstream media, for whom the crowdfund tally provided easy headlines (such as [This Company's Boss is A Code and They Just Made 127 Million Dollars](http://futurism.com/this-companys-boss-is-a-code-and-they-just-made-127-million-dollars/) or [Chiefless Company Rakes In More Than 100 Million Dollars](http://www.wsj.com/articles/chiefless-company-rakes-in-more-than-100-million-1463399393)).

More sober commentators and most members of the community realise that the tokens sold so far are not as such “committed” capital in the traditional sense of real money allocated in a VC-type fund closing, but free optionability to send Ether to Proposals on which the DTH reaches consensus.

In this respect, Daniel Larrimer, who stood at the cradle of BitShares, perhaps speaks for a broader school of sceptics [when he calls the DAO "Dead-On-Arrival"](https://steemit.com/crypto-news/@dan/is-the-dao-going-to-be-doa): a project fraught with such political, economic, technological and legal shortcomings that it is doomed to fail. Preston Byrne, counsel at [Eric Industries](http://erisindustries.com), in his recent post on ["#TheDAO: Broken But Worth Fixing"](https://prestonbyrne.com/2016/05/17/thedao-dont-walk-away-restructure/) is seen by many to add a voice of reason by identifying one of the key legal shortcomings of The DAO as it is currently conceived:

> My very strong suspicion is that the plain-English covenants made on funding proposals, the absence of legal certainty as to what THEDAO actually is and the nebulous and ever-shifting nature of THEDAO’s “membership,” will make it very difficult to properly assign ownership in these projects’ work product.
 
It is this very legal conundrum of The DAO wanting to break free from how working capital is currently allocated to ventures in need of funding, whilst preserving legal integrity without The DAO itself having to become a legal entity, that Otonomos proposes to solve.

## C. THESIS

Our thesis, which we hope to technologically fortify and legally validate, is that (1) The DAO, in contrast to what many seem to assume, does not need to become a body corporate in its own right in order to fund projects, including offline projects, and (2) that despite this lack of legal personality, benefits from the projects it funds can flow back to DTH and a high degree of safeguards about their individual participations can be achieved.

Testing this will provide a template for all future DAOs, and hence ultimately benefit all participants in a post-capitalist, “participalist” economy in which those projects most people want to see happen get funded frictionlessly.

D. DISSECTING THE LEGAL ISSUES

a. The nature of a DAO token sale

In the current legal framework, The DAO token sale is looked at by regulators as a crowdsale. In this respect, regulations governing crowdsales across jurisdictions make a fairly common distinction between reward-based vs. equity-based crowdfunding.

Reward-based crowdfunding is generally left largely unregulated, however there is legal precendent, especially in the United States, that any campaign in which contributors receive what smells, looks and feels like a “share” in the underlying project will be subjected to the full weight of applicable securities laws. This typically includes rules on who can and cannot be canvassed, the degree of accreditation of those who can ultimately invest, what degree of disclosure is required from investors, who can sponsor the actual offering, etc.

Scenario 1: The DAO only funds unincorporated projects on Ethereum

In our analysis, even if The DAO limits itself to funding unincorporated collaborative efforts on Ethereum, there is still a significant risk that its token sale will be considered an equity-based crowdfunding campaign: whilst there may be no formal stake by The DAO in the projects it funds, and the main economic motive for funding projects would appear to be the delayed gratification of expecting the price of Ether to rise as a result of more projects being built on Ethereum, there is a monetary reward from pro-rata ETH dividends accruing to individual DTH, a reward which is ultimately convertible into fiat currency.

We anticipate that as a result of the nature of this reward, regulators will consider The DAO and future DAO token offerings as an “investment” and securities regs may kick in.

Scenario 2: The DAO also funds incorporated ventures

Once the DTH were to agree that The DAO’s funding should go beyond pure digital collaborative efforts and include some sort of exposure to real-world companies, the need for safeguards for the DTH as investors may actually make it desirable — rather than merely painful — for existing securities laws to kick in.

Ultimately, it may be the actual developers of The DAO’s smart contract who benefit most from existing securities laws: no doubt regulators will “pierce the DAO veil” and ultimately hold them responsible as “sponsors” of the token sale if their crowdsale was not conducted in accordance with the law. 

The Ethereum Foundation itself took ample precautions in this respect:  the legal template for its initial coin offering, albeit expensive, helped keep its principals out of trouble with securities law enforcement.