# HQ Design Principles

## Work At the Highest Level
Set policies and strategies for products over detail, and let the increasing ability of agents plan for those strategies, and evaluate adherence to policies, in useful ways you might not have imagined.

Agent skills should be focussed on `implement these policies, strategies and processes` with additional detail in skill files only for specifics that agents need to do their work. Everything else should be in the policy/process/strategy documents, and regular checks made to migrate such material out of skills. There should be source of truth which is not agent technology specific, and is suited for human use, included publication on the HQ site.

## Use GitHub Objects Selectively
`Project` and `Discussion` have been tried, and not found useful so far. `Issue` is a good way to assign tasks to the human maintainer, such as decisions needed, either because it doesn't fit a PR, or because its too uncertain to warrant a PR yet.

### Implementation Concerns

If an agent creates it under owner's account, an Issue won't generate a notification, so doesn't show in inbox or GitHub phone app. A work around for this is to get a comment tagging the human automated after issue raised.

## Avoid the Bureaucracy Trap
Its easy to recreate a human bureaucracy, agents turning out lots of wordy detailed documents that nobody reads, which is far too much deja vu for me to cope with.

HQ focuses on **actionable results** - all of the regular routines result in a PR wherever feasible, an Issue where the maintainer needs to make a decision, do something an agent can't or where a PR isn't otherwise viable. Reports become an exception, done where there's a need either for additional detail, or proof of work for important tasks like security review where otherwise there'd be no bread trail outside of the agent's own logs.

## Avoid Routine Sprawl

Its easy to keep adding daily, weekly, monthly routines however that then becomes a maintenance issue of its own, especially for current Claude where each routine needs its own list of repos set.

Scheduled routines are organized by combination of team role and period, for example `hq: architect - monthly`. This will be broken down further only if a different agent model or environment is required.

### Retain Structured Data

Agentic use generally liberates from the need for YAML or TOML everywhere, since they'll handle unstructued data and config. However, that makes it harder to then use scripts with the same data, hence the use of `toml` for configuration. TOML is used rather than YAML, JSON etc because it has the fewest dependencies, and a bare python script can use.

## Offload Repetitive Work from Agents

Like humans, agents aren't ideal for repetitive, routine work - its wasteful of tokens and they're not as reliable as a script. Some tasks start as requiring intelligence and then become routine.

Move as much work to scripts, static site generator features (for example, automatic index pages), github facilities and similar, and use regular automated review to drive this. Replace, or partially migrate, scheduled agent routines to Github Workflows wherever possible.

## Reuse Selectively
Use the best skills for the job rather than building from scratch - these may be written with the help of people who know more about the domain and refined by a much larger community of use. 

Security auditing is a good example, where skills developed by cyber security experts working with agents are likely to outperform what a non-expert and agent produce.

Focus on selecting the best specialists, and keeping watch over their performance, obsolescence, better alternatives and gaps that might need other reusable skills, or new skills owned by the HQ.

### Counter Example

[Github Agentic Workflows](https://github.github.com/gh-aw/) seemed appropriate and HQ was reinventing some wheels, however in practice it used up lots of API tokens and didn't have much relevance for this size of organization.

