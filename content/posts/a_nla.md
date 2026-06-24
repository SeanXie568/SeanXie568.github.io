---
date: '2026-05-11T22:22:04-07:00'
draft: false
title: 'A_nla'
---
# Can LLMs Explain LLMs?

Anthropic’s [recent work](https://www.anthropic.com/research/natural-language-autoencoders) on Natural Language Autoencoders (NLA) is one of the most fascinating interpretability ideas I’ve seen in a while.

The premise feels almost sci-fi:  
take a model’s internal activations, compress them into natural language, then reconstruct the activations from the generated explanation.

At first glance, it feels like a breakthrough toward “reading model thoughts.”

But I think the paper quietly conflates two very different goals:

- reconstructing internal states
- faithfully interpreting them

And that distinction matters a lot.

## Reconstruction Is Not Explanation

The central training objective in NLA is roughly:

activation → language → reconstructed activation

If the reconstruction succeeds, the explanation is considered informative.

But reconstructability does not imply interpretability.

A compressed representation can preserve enough information for recovery without faithfully capturing the underlying computation in a human-understandable way.

Imagine the following setup:

- Person A observes someone’s brain activity
- Person A summarizes it in one sentence
- Person B reconstructs the brain activity from the sentence

Even if reconstruction works surprisingly well, it does not mean the sentence faithfully describes the person’s actual thoughts.

It may simply function as a learned compression protocol.

That is the core issue I keep coming back to with NLA.

The method demonstrates that natural language can carry recoverable information about activations. But it does not necessarily show that the language explanation corresponds to the causal structure of the model’s reasoning.

Those are very different claims.

## The Models May Be Speaking a Private Language

Another thing that makes me uneasy is that both the encoder and decoder come from the same model family.

That creates the possibility of what I’d call *interpreter collusion*.

The generated explanation may not actually be grounded in human semantics. Instead, it may act as a statistically efficient shorthand shared between related models.

In other words:

the explanation could be readable to another Claude without being interpretable to humans in the way we assume.

This is especially concerning because modern LLMs already share strong priors about language, abstractions, and latent structure. A decoder trained on similar distributions may recover activations from vague or underspecified descriptions that humans would consider incomplete.

The resulting explanations may therefore appear more meaningful than they really are.

## Natural Language Forces Anthropomorphic Narratives

Natural language also introduces another subtle distortion: it turns distributed statistical representations into coherent human narratives.

Once an activation becomes a sentence, we naturally start reading it as belief, intention, or reasoning.

Phrases like:

> “the model believed...”
> “the model wanted...”
> “the model realized...”

suddenly feel natural.

But the underlying activations may not correspond to explicit symbolic thoughts at all.

They may instead reflect weakly distributed patterns spread across many features, heuristics, or contextual correlations.

English sentences make those representations look far more coherent and agentic than they actually are.

This is not unique to NLA — it is a broader danger in language-based interpretability. Fluent explanations can easily create an illusion of understanding.

## What Would Make This More Convincing?

Despite these concerns, I still think this direction is genuinely valuable.

NLA could become a powerful tool for:

- auditing
- anomaly detection
- hypothesis generation
- debugging model behavior

But I think the field needs stronger faithfulness tests before treating these explanations as windows into model cognition.

A few examples:

### Cross-model validation

If an explanation generated from Claude activations can also reconstruct activations using unrelated models like GPT or Llama, that would provide much stronger evidence that the explanation reflects human-interpretable structure rather than family-specific shorthand.

### Causal intervention tests

If an explanation claims that an activation encodes deception, uncertainty, or safety reasoning, then manipulating those factors should causally change the activation in predictable ways.

Without intervention tests, explanations risk becoming post-hoc narratives.

### Sparse feature grounding

Instead of mapping activations directly into language, explanations could first be grounded in sparse, identifiable features (e.g. SAE features), then summarized into natural language.

That would move the method closer to mechanistic interpretability rather than semantic storytelling.

## Final Thought

I don’t think the danger of language-based interpretability is that the explanations are meaningless.

The danger is that they are plausible.

A readable explanation is not necessarily a faithful one. And as language models become increasingly fluent, distinguishing between the two may become one of the central challenges of interpretability itself.