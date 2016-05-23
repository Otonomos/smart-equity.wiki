In this chapter, we ask if by affording both DTH and The DOA's sponsors the protections under existing securities laws, we oblige The DAO itself to become an incorporated entity and its token holders shareholder-members?

Our thesis is that whilst this is doable, it is neither necessary nor desirable, and we propose a specific smart contract that aims to replicate the safeguards and rights shareholders enjoy under traditional corporate law to DTH in a non-incorporated DAO.

**1.  Is The DAO a Legal Persona?**

Preston Byrne, in his blog post quoted [above](https://prestonbyrne.com/2016/05/17/thedao-dont-walk-away-restructure/), states that the DAO is not a "legal person", which he defines as having its "own agency" allowing it to e.g. own property or perform "legally meaningful actions".

One reason why there is no legal personality is that there is no "agreement, in the traditional sense, between its members" (i.e. the DTH).  He continues:

> It is possible that a contractual relationship may exist if the “DAO Code” is sufficiently certain to create one. I doubt that EVM bytecode is going to be readable by most of the DAO’s users; if it were (and possibly even if it were not) it is possible that a partnership (less likely) or unincorporated association (more likely) will be deemed to exist between its members. 

He seems to conclude that, unless The DAO acquires a legal persona, it will be very difficult to properly assign ownership and hence receive dividends (the DAO%) in the projects The DAO funds.  

To bestow on the DTH the type of ownership rights that give traditional investors a pro rata claim on the economic output of a venture, this logic seems to imply that it is inevitable that they would all have to become shareholders in an separate legal entity to which they agreed to adhere.  In other words: The DAO needs to incorporate.

**2.  Introducing Smart Synthetic Equity**

Whilst we coincide with the above legal analysis that The DAO, as currently coded, falls short of being a "body corporate" with legal personality separate from that of the DTH, we believe smart contracts can replicate the legacy shareholder rights, including the right to receive a pro-rated dividend and benefit in the economic upside from a sale of the projects the funded.

The SSE is a key smart contract we interpose between The DAO and its portcos to automatically enforce payments of dividends ("the DAO%") and sale proceeds upon exit to the DTH and safeguarding their economic interest, without them in any way being shareholders in The DAO or The DAO itself becoming a legal separate entity.  In addition, it gives the DTH a trustless way of allocating working capital to the project they agreed to fund, and a tool to adjudicate spending at the portfolio company level.  Finally, it gives the DTH the ultimate power to pull the plug on projects by halting the drop feeding of the funds under the smart contract.  

At an operational level, the SSE is envisaged to work as follows according to the [concept code](https://github.com/Otonomos/smart-equity/blob/master/Contracts/SSE.sol) we posted in our GitHub:

![](https://github.com/Otonomos/smart-equity/blob/master/Flowcharts/ProcessFlowSSE.png)

* To the left, we listed the Project Owner.  This can be either a legal entity, i.e. an incorporated real-world company, a virtual entity, being an unincorporated collaborative Ethereum project, or an individual, for instance a researcher of a project that contributes to Ethereum's core protocol.
* The Project Owner adds four ingredients to the basic SSE smart contract creation: how much equity the Founders of the project retain, the accounts payable of the project, the revenue forecasts and the dividend terms.
* Once the contract is authored, it constantly checks against the project's actual payables, P&L, and revenue metrics for the specified periods if time (only payables for the initial period 1 to n, and payables and receivables over the subsequent periods n to N).
* Revenue comes from the Consumers bottom centre.  These can be individuals or companies who pay for the Project's services.  In the digital context, this could be transactions volumes.  For more traditional businesses, this could be invoiced sales revenue from products or services it offers B2C or B2B.  Key is that all revenue flows back into the SSE.
* This SSE is the central node of the scheme and is also the wallet into which the DTH, and possibly other parties such as traditional VCs or individuals that co-invest wit The DAO, dripfeed the working capital of project.
* The SSE checks sales revenue against costs, distributes the surplus according to the agreed dividend split, which will reflect the pro rata funding by each of the participating investors, and ultimately apportions the sales proceeds when the project has an exit by way of trade sale or public offering, part of which will also fall to the Founders pro rata their stake in the Project.

Further iterations of the SSE can include options schemes that entitles Founder teams or managers to an increase of their equity, locks can be put on shares to prevent transfer by key team members, liens on shares that have been collateralised can be recorded on blockchain, etc.  

However, at its core, the SSE replaces the claims and safeguards real-world investors negotiate when funding real-world businesses.   



**3. The DAO as Decentralised Trust**

As such, it is the cornerstone of our proposal and brings The DAO closer to the tried-and-test common law Trust structure, in which the DTH are beneficiaries of a trust that puts their assets to work, without however centralising all economic and political decision making in the hands of the trustee.  




The SSE acts as the trustless adjudicator of the performance of the projects funded by The DAO.

(“portcos”). This SSC has the double function of (1) acting as a trustless budget management tool to administer the Ether allocted per project, and (2) safeguard that DTH receive dividends and sales proceed when a project exits pro rata their contributions to the project.