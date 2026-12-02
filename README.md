# simio-human-bias

**Motivating Bias-Aware Models: Simulating Human Bias in Restaurant Kitchen Systems**

A discrete-event simulation, built in [Simio](https://www.simio.com/), that shows how a person's *biased* view of risk changes both what they do and how well the whole system performs. A simple burger kitchen stands in for any decision with uncertain outcomes: a cook picks between three grills, each trading cooking speed against the chance of burning the burger.

Robots and planning systems often assume humans are approximately rational (Boltzmann-rational). This project shows that when people are risk-sensitive, or simply optimistic or pessimistic, their behavior and the system's results can drift a long way from what a rational model predicts. That is the argument for bias-aware human models such as Cumulative Prospect Theory (CPT).

> Course project for EGR 608 Advanced Simulation, Arizona State University (Spring 2023). The full write-up is in [`full_report.pdf`](full_report.pdf).

## Repository contents

| File | Description |
| --- | --- |
| [`submission_model_MasonSmith.spfx`](submission_model_MasonSmith.spfx) | Simio project with the kitchen model and the experiment |
| [`full_report.pdf`](full_report.pdf) | Full report: literature review, system formulation, verification, results and discussion |
| [`figures/`](figures) | Figures taken from the report and used in this README |

---

## The discrete-event model

![Simio model of the kitchen system](figures/simio_kitchen_model.png)

*The Simio model. Orders arrive at the POS source and wait at the ingredients buffer. At the `bias_selector` node the cook switches between a risk-averse and a risk-seeking policy, which sends each order to one of three grill servers. Burnt orders loop back to their grill; finished orders go to the delivery sink.*

The kitchen is a queueing network made of Simio's standard objects:

| Object | Name | Role |
| --- | --- | --- |
| **Source** | `POS` (point of sale) | Creates `order` entities with exponential interarrival times (mean 0.75 min) |
| **Server** | `ingredients` | Zero-time buffer that holds orders until a grill's input queue has room |
| **Servers** | `hot_grill`, `medium_grill`, `cold_grill` | Cook orders. Processing time is Triangular(τᵢ − 1, τᵢ, τᵢ + 1), and each grill has a fixed burn probability pᵢ |
| **Sink** | `delivery` | Records `TimesProcessed` for each order, then destroys it |
| **Worker** | `Cook` | Follows a fixed, biased routing policy |

![Order interarrival distribution](figures/order_interarrival.png)

*Interarrival times of orders at the POS source.*

### Grill parameters

The grill settings were picked so that every grill has **the same expected value to a rational cook**. Any preference a cook shows for one grill is therefore caused by bias alone.

| Grill | Mode cook time τᵢ | Burn probability pᵢ | Capacity cᵢ | Input queue kᵢ |
| --- | --- | --- | --- | --- |
| `hot_grill` | 3 min | 0.475 | 4 | 2 |
| `medium_grill` | 4 min | 0.300 | 4 | 2 |
| `cold_grill` | 5 min | 0.125 | 4 | 2 |

Because a burnt burger has to be cooked again, the expected total cooking time is a geometric series:

$$\bar{\tau}_i = \sum_{n=1}^{\infty} \tau_i \, p_i^{\,n-1} = \frac{\tau_i}{1 - p_i} \approx 5.71 \text{ min for all } i$$

---

## Discrete state modeling

Each order is a Simio `ModelEntity` that carries two state variables:

- **`order.state`**, one of `{empty, raw, cooking, burned, finished}`
- **`order.TimesProcessed`**, the number of cooking attempts, used to count wasted patties and to compute profit

Server events drive the order through this state machine:

```mermaid
stateDiagram-v2
    [*] --> empty: created at POS
    empty --> raw: picked up at ingredients
    raw --> cooking: enters grill i (TimesProcessed += 1)
    cooking --> burned: p_i
    cooking --> finished: 1 - p_i
    burned --> cooking: routed back to same grill (priority)
    finished --> [*]: delivery sink (tally TimesProcessed)
```

### State-dependent routing

Link weights in the network are set from entity and system states:

1. **Grill output nodes.** These route on `order.state`. A `burned` order goes back to its grill's input, ahead of new orders. A `finished` order goes to `delivery`.

   $$\omega(\text{order\_burned}) = \mathbb{1}[\text{order.state} = \text{burned}], \qquad \omega(\text{order\_finished}) = 1 - \omega(\text{order\_burned})$$

2. **`bias_selector` node.** This picks the cook's *risk mode* from the system state, using the number of orders in the system *L* against a threshold λ = 5:
   - L < λ: **risk-averse** (A). The cook avoids possible losses and prefers the cold grill.
   - L ≥ λ: **risk-seeking** (S). The cook gambles on faster cooking and prefers the hot grill.

   This follows the *four-fold pattern* of risk attitudes: people avoid risk when a choice looks like a possible loss and take risks when it looks like a possible gain.

3. **`risk_averse` / `risk_seeking` nodes.** These route to each grill with probability π_B(i), the cook's biased policy in the current mode B ∈ {A, S}.

```mermaid
flowchart LR
    POS([POS source]) --> ING[ingredients]
    ING --> BS{bias_selector<br/>L &lt; 5 ?}
    BS -- yes --> RA((risk_averse<br/>π_A))
    BS -- no --> RS((risk_seeking<br/>π_S))
    RA & RS --> H[hot_grill]
    RA & RS --> M[medium_grill]
    RA & RS --> C[cold_grill]
    H & M & C -- finished --> D([delivery sink])
    H -- burned --> H
    M -- burned --> M
    C -- burned --> C
```

---

## Modeling human bias

### Rational baseline

The value of a grill is the inverse of its expected total cook time, vᵢ = (1 − pᵢ)/τᵢ. A Boltzmann-rational cook chooses each grill with probability proportional to that value:

$$\pi(i) = \frac{\exp(\beta \hat{v}_i)}{\sum_{j \in \{h,m,c\}} \exp(\beta \hat{v}_j)}, \qquad \beta = 10$$

All three vᵢ are equal, so the rational policy is uniform: π₀(i) ≈ 0.33.

### Biased perception with the Prelec weighting function

Biased cooks do not see the true burn probability p. They see a distorted p̂ given by the Prelec probability weighting function:

$$\hat{p}(p) = \exp\left(-\delta\,(-\log p)^{\gamma}\right)$$

The perceived probability gives a perceived value v̂ᵢ, which then sets the policy. Combining two attitudes with two risk modes gives three worker types:

![Probability weighting functions for each worker](figures/probability_weighting.png)

*Perceived and true burn probability. Black is the rational worker, blue the pessimist (overweights burning) and red the optimist (underweights burning). Solid lines are the risk-averse policy π_A and dotted lines the risk-seeking policy π_S.*

| Worker | Mode | p̂ₕ | p̂ₘ | p̂꜀ | π(hot) | π(medium) | π(cold) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Rational | A / S | 0.48 | 0.30 | 0.13 | 0.33 | 0.33 | 0.33 |
| Pessimistic | Averse | 0.67 | 0.57 | 0.41 | 0.30 | 0.31 | 0.40 |
| Pessimistic | Seeking | 0.51 | 0.41 | 0.29 | 0.46 | 0.29 | 0.25 |
| Optimistic | Averse | 0.40 | 0.29 | 0.18 | 0.55 | 0.27 | 0.18 |
| Optimistic | Seeking | 0.18 | 0.11 | 0.06 | 0.78 | 0.16 | 0.06 |

---

## Verification

To check the model, the routing was forced onto one grill at a time (100 replications × 50 h, 10 h warm-up). Each grill should then give a time in system of about τ̄ = 5.71 min.

![Model verification](figures/model_verification.png)

*All three single-grill runs match the theory. The small offset of about 0.15 min comes from travel time along the paths.*

## Experiment and results

Each worker type was run for 100 replications × 100 h with a 10 h warm-up. The responses were grill utilization ρᵢ, orders in system *L*, time in system *W* and profit per hour:

$$P/\text{hr} = \frac{n_{dest}}{T_{sim}}\left(8 - 2\,\bar{n}_{proc}\right)$$

(Each burger sells for $8 and each patty costs $2.)

### Process: grill utilization

![Grill utilization by worker](figures/grill_utilization.png)

*Utilization of the hot, medium and cold grills (left to right) for each worker.*

- **Rational:** hot ≈ medium ≈ cold, with no preference
- **Pessimistic:** cold > medium > hot, preferring the safe option
- **Optimistic:** hot ≫ medium ≫ cold, a strong preference for the gamble

The optimist drifts much further from rational behavior than the pessimist does. This difference in sensitivity was not designed in; it emerged from the simulation.

### Performance: L, W and profit

![System performance by worker](figures/system_performance.png)

*Orders in system L, time in system W and profit per hour for each worker.*

| Worker | Profit / hr |
| --- | --- |
| Rational | **$430.76** |
| Pessimistic | $414.89 |
| Optimistic | $388.71 |

Ranked from best to worst, the rational worker beats the pessimist, who beats the optimist, on every system metric. For profit, the 95% confidence intervals of the three workers do not overlap.

## Takeaways

- **Bias changes outcomes, not just beliefs.** Distorted perception of probability spreads through the queueing system and lowers throughput and profit.
- **Scheduling.** The optimist is most harmful when the kitchen is busy, because heavy load triggers risk-seeking and a 78% preference for the hot grill. A bias-aware manager would put the pessimist on busy shifts and the optimist on quiet ones.
- **Human-robot interaction.** A robot that assumes a rational partner will mispredict human actions. Bias-aware models such as CPT let an agent anticipate these deviations and plan around them.

## Running the model

1. Open `submission_model_MasonSmith.spfx` in Simio.
2. In the **Experiments** window, each scenario sets one worker's policy link weights (π_A, π_S) as model properties.
3. Run the experiment and compare the responses (ρₕ, ρₘ, ρ꜀, L, W, P/hr) across scenarios.

## Keywords

Human-robot teaming · risk-sensitivity · cognitive bias · Cumulative Prospect Theory · discrete-event simulation · Simio
