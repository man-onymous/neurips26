## Reviews
	- ### Reviewer_BHk7
		- **Rating:** 5
		- **Confidence:** 2
		- #### Summary
		    The paper studies how a regulator can incentivize a company to train their models so that they respect some desired risk regulations. The key component is that both parties have access to samples from the data distribution yet they evaluate their objectives on independent samples, which can create an asymmetry that may create a phenomenon, the so-called Lossgate where one regulation rule is violated by the company model yet this violation is undetectable by the samples the regulator observed. They introduce a model where a repeated Stalckberg game takes place where at each round the regulator announces publicly a set of regulations K and  a vector b where $b_k \in \mathbb{R}$ is the maximum risk the regulator is willing to accept on regulation k, as well as penalties C.  Under regularity conditions, they first prove that the empirical pareto frontier of the company and the regulator is a good approximation for the population frontier, and that they are close in Haussdorf distance. Importantly, they provide an algorithm PARETOPLAY which recovers $\epsilon$ correlated equilibria and analyse its convergence guarantees.
		- #### Strengths and Weaknesses
		    **Strengths.**
		    The paper is well motivated, with a key application in algorithmic regulation and AI safety. I appreciated the various explanatory comments in the main body, which made the high-level structure easier to follow. The key theorems are interesting, as they provide a computable guarantee for when regulators can ensure that their regulatory checks and penalties are sufficient. I also appreciated the effort to extend the results to the case of distribution shift.
		    
		    **Weaknesses.**
			- The paper motivates the setting by saying the regulator does not have the company’s data, so there is measurement asymmetry. But A6 assumes an audit oracle $\mathrm{Audit}:S\to \mathbb R^{|\mathcal K|+1}$ such that, for the released model $\hat s, \|\widetilde R_r-\ell(\hat s;D)\|_2\le \xi$ with high probability. Hence, the regulator has an independent mechanism that estimates the true population loss vector accurately up to some value.
			  Minor.
			- In definition 5, as written PF(Di) contains losses, yet in the definition of dominance gap $\mu$ it contains parameters s.
			- Some symbols in assumptions A1-A6 are not introduced before. Maybe describe them with words, as you refer them  (e.g in A6, describe what is $\tilde R$.
			- In collar 9 can you explain if the C constant depends on any parameters?
		- #### Scores
			- Quality: 3
			- Clarity: 3
			- Significance: 3
			- Originality: 3
		- #### Questions
			- Can you clarify: (i) what concrete regulatory settings make A6 realistic; (ii) how small $\xi$ must be in practice for the guarantee to be meaningful; (iii) whether re-training on D_{\rm reg} is actually sufficient for the regulated objectives considered in the experiments; and (iv) which parts of the result fail if the regulator only has noisy samples or limited black-box access rather than such an audit map. This assumption seems central to the theorem rather than a minor technical condition.
			- In definition 5, I think the writeup is a little bit  confusing with the phrase “for all k, strictly for some k”. I assume you mean, that s dominates s’, whenever the risk at s is no more than the risk at s’ for all k **and on top of that there exists some k** that s risk is strictly better.
			- Can you explain why A3 is a standard assumption?
			- In Corollary 9, what is the C constant, meaning does it depend on any parameters?
		- #### Limitations
		    Adressed at weaknesses and questions.
	- ### Reviewer_4uDb
		- **Rating:** 2
		- **Confidence:** 3
		- #### Summary
		    The paper studies the ML regulation problem in the framework of a repeated Stackelberg game, where in each iteration, a regulator commits to their tolerated risk bounds, and then a company optimizes a model to achieve high accuracy while insuring low penalties from risk violations. The main result establishes convergence to subgame-perfect correlated equilibrium under the ParetoPlay algorithm.
		- #### Strengths and Weaknesses
		- Strengths:
			- The framing of regulation under strategic actors as a repeated Stackelberg game is clean and interesting. The problem of equilibrium computation and convergence under this framework is very relevant in analyzing the repeated interaction.
		- Weaknesses:
			- I found the interaction setup to be confusing and not very clearly presented. The paper sets up every round of the interaction as a Stackelberg game. However, I’m not sure what the role of a “correlating device” in a two-player Stackelberg game is, given that the follower can observe the leader’s action and best respond. Even in an incomplete information setting, the follower should best respond given their beliefs. This makes me wonder if D is just functioning as a shared prior that allows players to form beliefs about the other's private information, rather than a correlating device in the usual sense of correlated equilibria.
			- Relatedly, correlated equilibrium is not, to my knowledge, a standard equilibrium concept for Stackelberg games, and the equilibrium defininition given (Definition 4) doesn’t explicitly define correlated equilibrium in this setting. Also, why do companies deploy randomized strategies in this model, if the follower always has a pure strategy best response, and why is the company’s response function not always the best response function? It would be useful to clarify this.
			- Other aspects of the repeated game setup are also ambiguous. For instance, data asymmetry is a central motivation of the paper, but its role in the repeated game is not clear. Are new datasets drawn at iteration, or only once upfront?
			- I'm also confused what the main claim is. The central motivation as described in the text is to avoid the "lossgate" failure mode. However, the paper does not explicitly show or cite a result establishing that lossgate can occur. And, the main result shows convergence to SPCE, but it’s not explicit whether equilibrium implies that lossgate cannot occur.
			- Overall, I found the paper fairly hard to follow and it difficult to evaluate the technical results.
		- #### Scores
			- Quality: 2
			- Clarity: 2
			- Significance: 2
			- Originality: 3
		- #### Questions
		    See above for questions.
		- #### Limitations
		    yes
	- ### Reviewer_26U6
		- **Rating:** 2
		- **Confidence:** 3
		- #### Summary
		  The paper proposes SPECGAME, an infinitely repeated discounted Stackelberg game between a regulator and a strategic company, for studying ML risk regulation under independent audit data. The paper also introduces the PARETOPLAY algorithm and evaluates frontier convergence, penalty design, audit frequency, and the so-called Lossgate phenomenon in experimental settings involving trade-offs among fairness, privacy, and accuracy. The problem setting is practically relevant, but I believe the current manuscript has serious definitional and proof-related issues in its core theoretical chain, and the experiments do not sufficiently support the main theoretical conclusions.
		- #### Strengths and Weaknesses
			- Strengths: The paper focuses on the information asymmetry that arises when a regulator and a company evaluate the risks of the same ML system using independent data. It points out that a strategic company may exploit this measurement gap to evade audits. Formalizing this issue as a repeated Stackelberg game is meaningful, especially for high-risk ML settings such as fairness, privacy, and compliance auditing.
			- Weaknesses:
				- 1. In a standard correlated equilibrium, a correlation device sends private signals to different players, where these signals are generated from a joint distribution and are related to recommended actions. In this paper, however, the regulator and the company merely draw independent samples from the same fixed distribution \(D\). Conditional on \(D\), these samples are essentially independent, rather than correlated action recommendations produced by a mediator. Even if the two empirical Pareto frontiers converge to the same population frontier as the sample size grows, this seems closer to a common prior or a shared statistical environment than to a correlation device in the usual sense. The paper needs to more clearly distinguish between “a common distribution leading to consistent estimation” and “correlated recommendation signals used to coordinate actions in a correlated equilibrium.”
				- 2. The paper claims that, under mixed strategies, the Pareto frontier satisfies the formula on page 4, line 144. This generally does not hold. The Pareto frontier of the convex hull of the achievable objective set is usually not the entire convex hull of the original Pareto frontier. Many points inside the convex hull may be dominated, and projection onto \(\mathrm{conv}(PF(D))\) does not guarantee obtaining a Pareto-efficient point.
				- 3. The quantity defined in Definition 5, on the last line of page 5, should not generally be strictly positive. The proofs of Lemma 2 and Theorem 3 rely heavily on this dominance gap for frontier stability, so the core convergence result is currently not convincing.
				- 4. Even if all loss functions converge uniformly, Hausdorff convergence of the empirical Pareto set usually requires stronger set-valued stability, margin, or identification conditions. The current assumptions A1–A4 do not seem sufficient to rule out spurious efficient points far from the population frontier caused by empirical noise.
				- 5. In Theorem 3, \(n\) denotes the dataset size for each agent. However, in Appendix F.2, \(n\) denotes the number of frontier points subsampled from a densified Pareto proxy. These are different quantities, so the experiment does not directly validate the stated statistical sample-complexity result.
		- #### Scores
			- Quality: 2
			- Clarity: 2
			- Significance: 2
			- Originality: 3
			- #### Questions
				- 1. Why is the dominance gap \(\mu\) in Definition 5 necessarily positive? Should it instead be defined as the minimum margin from a non-Pareto point to one of its dominating Pareto points? If the current definition is kept, how does the proof of Lemma 2 handle the common case where \(\mu \le 0\)?
				- 2. The independently sampled \(D_{\mathrm{reg}}\) and \(D_{\mathrm{comp}}\) are independent conditional on \(D\). Can the authors more rigorously explain how these independent samples constitute the “correlated” action recommendations required in a correlated equilibrium, rather than merely a common prior or common environment?
				- 3. In Algorithm 1, \(s \sim r(b)\) is a distribution over model parameters, but Definition 3 writes the cost as
				       \[
				       \mathrm{cost}_i\left(\mathbb{E}_{s \sim r(b)}[s]\right).
				       \]
				       If \(S\) is not a linear space, or if the loss is nonlinear, why is it valid to take the expectation of model parameters and then evaluate the cost?
		- #### Limitations
		    yes