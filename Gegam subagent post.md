In practice, subagents aren't needed in most cases, and they only degrade the quality of the implementation. And it seems like this dumb trend of spinning up dozens or hundreds of parallel agents is slowly dying off

1. The parent does a terrible job of passing context to the subagent. Then it does a terrible job of tracking progress. The subagent, in turn, does a terrible job of passing back the result. This cycle of laziness, inattention, and architectural flaws in the harness only keeps you from getting a decent result. Add a whole network of subagents on top, and everything goes to shit. So much for the illusion of speed

2. You burn more tokens per unit of work than if you did everything sequentially. I don't know how the calculation works, but I suspect you're reserving more compute and getting charged more tokens for it

3. Learning to split up tasks properly, without conflicts, is very hard. The parent agent will almost always get the areas of responsibility and the task decomposition wrong. Even if the subagents implement everything correctly within their own tasks, they're bound to miss the potential impact of the others working in parallel. Isolated modules are a myth. There's always some degree of impact

4. Agents have had effective memory and context compaction for a long time now. They can handle very long sessions. They can lay tasks out sequentially and work through them one by one, adjusting for nuances and the impact on the whole system. This significantly improves the quality of the implementation. Plus, you no longer have to run a bunch of parallel tests several times over, which speeds things up a lot

Use subagents if you need to:

1. Run an independent audit of the implementation

2. Keep an observer around to confirm actions and react to triggers. Basic automation and workflows

3. Audit a large project. For example, use Ultra mode to gather all the information on the project and plan the next steps.