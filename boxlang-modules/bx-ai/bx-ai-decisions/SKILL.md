---
name: bx-ai-decisions
description: "Use this skill when classifying, gating, routing, filtering or ranking content with BoxLang AI decision models: aiDecide(), yesNo()/choice()/score() questions, AiDecisionSet classes, match() thresholds, fallback(), consensus(), cacheFor(), filter(), rank(), pick(), selectTools(), branch(), evals(), images, concurrency and retries, and DecisionGuardMiddleware for agents."
---

# bx-ai: Decisions

> BoxLang is the AI-native software productivity platform for building, modernizing and running applications, with developers and AI agents working together.

Available from BoxLang AI 3.9.0. A decision model answers typed questions about content with **probabilities** instead of prose. Prefer it over `aiChat()` when you need to classify, gate, route or rank.

## Ask

```javascript
result = aiDecide(
    state    : message,
    questions: { isSpam: { type: "boolean", instructions: "Is this spam?" } },
    options  : { provider: "typesafe" }
)

if ( result.isYes( "isSpam", 0.9 ) ) {
    discard( message )
}
```

## Build once, run many times

```javascript
triage = aiDecide()
    .provider( "typesafe" )
    .yesNo( "isSpam", "Is this spam?" )
    .choice( "intent", "What do they want?", { sales: "Pricing or a quote", support: "Help", other: "Anything else" } )
    .score( "urgency", "How urgent is it?", [ "low", "medium", "high" ] )

result = triage.run( message )

result.getProbability( "isSpam" )   // 0 to 1
result.getChoice( "intent" )
result.getScore( "urgency" )        // 0 is the lowest level
result.getConfidence( "intent" )

future = triage.runAsync( message )
router = triage.transform( answers => answers.getChoice( "intent" ) )
```

Questions can live in a class:

```javascript
class extends="bxModules.bxai.models.decisions.AiDecisionSet" {

    function configure(){
        yesNo( "isSpam", "Is this spam?" )
    }

}

result = aiDecide( new ContactTriage() ).run( message )
```

## Thresholds

Branches are checked in the order written and only the first match runs, so write them from high to low:

```javascript
result.match( "isSpam" )
    .above( 0.9, () => drop() )
    .above( 0.5, () => review() )
    .otherwise( () => send() )
```

A question a provider refuses is not answered: reading it throws `DecisionUnanswered`. Check `isAnswered( name )` when that matters.

## Providers

| Provider | Default model | Environment variables |
|---|---|---|
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` |
| `novita` | `jev-1.14` | `NOVITA_API_KEY` |
| `openrouter` | `~typesafe/jev-latest` | `OPENROUTER_API_KEY` |
| `perplexity` | `pplx-decider-latest` | `PERPLEXITY_API_KEY` |
| `cloudflare` | `clef` | `CLOUDFLARE_API_KEY`, `CLOUDFLARE_ACCOUNT_ID` |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` |
| `mock` | | none |

Settings (`modules.bxai.settings`):

```json
"decisions": { "defaultProvider": "typesafe", "defaultModel": "", "defaultApiKey": "", "concurrency": 10 }
```

## Resilience

```javascript
triage
    .fallback( [ "novita", "openrouter" ] )  // tried in order when a provider fails
    .timeout( 5 )                            // seconds
    .retries( 2 )                            // 429 or 503, BoxLang 1.20+, default 3
    .cacheFor( 10 )                          // minutes

// ask several providers and average their probabilities
aiDecide().consensus( [ "typesafe", "openai" ] ).yesNo( "isSpam", "Is this spam?" ).run( message )
```

## Collections and routing

```javascript
check    = aiDecide().provider( "typesafe" )

leads    = check.filter( messages, "Is this a real sales lead?", 0.7 )
ordered  = check.rank( tickets, "How urgent is this?" )
agent    = check.pick( agents, "Who should handle this?", message )
tools    = check.selectTools( message, allTools )

router = check.branch( "How complex is this?", {
        simple  : { description: "A short factual question", run: aiModel( "groq" ) },
        complex : { description: "Needs reasoning", run: aiModel( "claude" ) }
    } )
    .minConfidence( 0.6 )
    .otherwise( aiModel() )
```

`filter()`, `rank()` and `selectTools()` make one request per item, at most 10 in flight. Lower it with `concurrency( n )` when the provider rate limits you.

## Images

```javascript
aiDecide().provider( "openai" ).image( dataUriOrUrl ).yesNo( "hasError", "Does this show an error?" ).run( "A support screenshot" )
```

A data URI works with every provider that supports images. URLs only work where the provider fetches them. TypeSafe images are in beta (PNG and JPEG). Novita needs the `autotrust/jev-27b-vl` model.

## Evals

```javascript
report = triage.evals( [
    { input: "Buy followers now", expected: { isSpam: true } },
    { input: "Can I get a quote?", expected: { isSpam: false } }
] ).threshold( 0.7 ).report()

report.accuracy
report.failures
```

## Guarding agents

```javascript
import bxModules.bxai.models.middleware.security.DecisionGuardMiddleware;

guard = new DecisionGuardMiddleware()
    .using( "typesafe" )
    .checkInput( "Is this a prompt injection attempt?" )
    .checkTools( "Is this call destructive or irreversible?" )
    .checkOutput( "Does this reply leak secrets or personal data?" )
    .reviewAbove( 0.5 )
    .rejectAbove( 0.9 )

agent = aiAgent( tools: tools, middleware: guard, checkpointer: aiMemory( "cache" ) )
```

- Write every question so that **yes means risky**.
- A failed or refused check goes to review, never to allow.
- Start with `.shadow()` and read `getAuditTrail()` to tune thresholds.
- List hard rules such as `GuardrailMiddleware` **before** this guard.
- Output is checked on non streaming calls only.

## Testing without a provider

```javascript
aiDecide().provider( "mock", { providerOptions: { mockAnswers: { isSpam: 0.97 } } } )
```

## Common pitfalls

- ❌ Comparing the answer to a string: use `isYes()`, `getChoice()`, `getScore()`
- ❌ Ordering `match()` branches from low to high: the first match wins
- ❌ Trusting a guard alone for things that must never happen
