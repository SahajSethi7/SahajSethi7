# Sahaj Sethi

I’m pursuing an M.Sc. in Mathematics and a B.E. in Electronics and Communication Engineering at **BITS Pilani**. I build AI agents and design experiments to understand how they reach their answers.

## [Algorithm recall in coding agents](https://github.com/ShooterDelta/Recall_Not_Discovery_-Bin_Packing-)

*Thesis research with Samyek Jain under the supervision of Prof. Dhruv Kumar*

Would a coding agent recognize online bin packing if we called it **GPU scheduling**? We compared the agent’s choices with DeepMind’s FunSearch heuristic, one placement at a time.

- [Original experiment](https://github.com/ShooterDelta/Recall_Not_Discovery_-Bin_Packing-/blob/main/RESULTS.md) — In **8 of 9 runs**, including all six disguised as GPU scheduling, the agent matched FunSearch on all 200,000 placements within three attempts.
- [Follow-up study](https://github.com/ShooterDelta/Recall_Not_Discovery_-Bin_Packing-/blob/main/rq2_structural/RESULTS_RQ2.md) — We varied the wording and problem structure across two Claude models. Only one of 40 sessions reproduced FunSearch, but **33 of 40** matched the Sum-of-Squares algorithm on at least 90% of placements.

## [Text-to-SQL agent](https://github.com/SahajSethi7/sql-agent)

I built a Python agent that answers questions like “Which five customers spent the most?” Gemini generates read-only SQL, and the agent reruns the query in DuckDB against TPC-H data in Parquet. Each answer includes the SQL so you can check it.

My [analysis of the logs](https://github.com/SahajSethi7/sql-agent/blob/main/DEBUG_NOTES.md) showed that schema lookups accounted for 56% of tool calls. Giving the agent the schema up front cut model requests by **26%** (147 to 109) on the same 33 questions. It passed all 33 cases, up from 32.

## More projects

| Project | What I built |
| --- | --- |
| [Root cause analysis assistant](https://github.com/SahajSethi7/agentic-rca-mcp) | A local tool that retrieves similar incidents and drafts reports using 5 Whys, Fishbone or Fault Tree analysis. |
| [EV charging and queueing](https://github.com/SahajSethi7/ev-charging-queueing) | Demand forecasts and a queue simulator built from 441,077 charging sessions across 13 stations. |
| [Hermite wavelet solvers](https://github.com/SahajSethi7/hermite-wavelet-fractional-pdes) | Numerical experiments comparing wavelet and finite difference methods for time-fractional PDEs. |
| [Speech command recognition](https://github.com/SahajSethi7/speech-commands-kws-cnn) | A six-class PyTorch keyword spotter that achieved 93% accuracy on held-out audio. |
| [Arduino](https://github.com/SahajSethi7/Arduino) | Early experiments with sensors and embedded hardware. |
