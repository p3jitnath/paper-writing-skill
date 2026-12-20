# Scientific prose conventions

Use Good Writing through the [shared writing guidance](../SKILL.md#shared-writing-guidance) for general prose and evidence-based comparisons. Apply the scientific and house conventions here to the edited passage and its necessary context. Use British English only as a fallback when no variety is established. Preserve literal code, symbols, citation keys, official titles, names, and quotations.

## Punctuation

Apply the [prose punctuation rule](../SKILL.md#prose-punctuation) to authored manuscript text, headings, captions, and notes. Remove semicolons and colons by recasting the sentence, preserving the rule's title, literal-syntax, and protected-text exceptions. A punctuation scan complements the contextual read and does not replace it.

## Audience and writing convention

For research manuscripts, use polished and fluid publication-quality academic English. When the target is the Journal of Advances in Modeling Earth Systems (JAMES), carry that academic convention through the manuscript and captions. Verify current venue requirements separately when submission work is requested. An explicitly requested teaching audience still governs the depth of explanation.

Apply the requested audience and writing convention to every authored surface, including short labels and supporting documentation. For a first-year undergraduate audience, introduce the physical idea in familiar language, define unfamiliar terms and abbreviations before relying on them, state units and explain what each equation does. Preserve the necessary science and use connected clauses rather than a sequence of unexplained short statements. A project adaptation of a writing standard does not establish formal compliance with the official standard.

Begin with the wider scientific motivation selected by the project before introducing the tool or implementation. For an Earth system model development project, explain the need to represent interacting physical processes and the relevant development problem before narrowing to code generation. Retain the [introduction opening and citation requirements](../section_rhetorical_moves/introduction.md#opening-and-citation-requirements) when writing a full paper introduction. A short poster Motivation panel follows its own agreed format.

A Summary should state what was done or found and the conditions under which it holds. When a reusable skill or instruction set is part of the contribution, explain its development and role in Methods, then state the supported outcome in Summary. Do not substitute an empty claim of usefulness, promise or importance for that explanation.

## Scientific argument

Build a continuous argument through observation → problem → response → result → consequence across the relevant passage and sections. Establish the observation or premise, explain the problem it exposes, motivate the response, report the supported result and identify its scientific consequence. Keep the first two introduction paragraphs devoted to context and motivation. Every sentence must advance the argument through necessary context, a definition, reasoning, evidence, interpretation or consequence. A sentence that only lists a disconnected fact needs its scientific role made explicit, or removal when redundant and within scope.

When a supported result exposes a trade-off that motivates the next scientific or methodological step, explain that connection explicitly.

## Connected explanation

Use Good Writing's first-use guidance for terms and for abbreviations in the abstract, introduction and conclusion. Define symbols, metrics and architectural components before relying on them. Explain each component's function in the architecture and what each metric measures, with its units, reference and direction of improvement where relevant. After a long gap, add a brief reminder and a verified section cross-reference when helpful.

At a tool's first mention, state its role and cite the verified primary source, such as the original paper or official documentation. For example, introduce “the Dr Hook profiler” with the source that documents its profiling role rather than using the name without explanation. Verify the source and relevant version before adding the citation. During proofreading, flag an uncertain role or missing source rather than inventing a definition or reference.

For substantial drafting, give each paragraph and section a distinct job within the scientific argument. Question → result → interpretation and object → operation → consequence can organise individual explanations within the wider observation → problem → response → result → consequence progression. The progression spans the argument and does not require all five moves in every paragraph. Retain the definitions and premises that make compressed prose understandable. Short definitions and longer linked explanations are both appropriate. Sentence length, opening words and punctuation are not quality tests by themselves.

Introduce an equation's purpose, define new notation, and explain a useful sign, limit, invariant, or consequence. Avoid word-for-word restatement of symbols. Use [mathematical methods](mathematical-methods.md) when changing formulas, assumptions, or computational claims.

## Tone and subsection titles

Use diplomatic, measured language when clarifying distinctions, nuances, limitations or uncertain interpretations. Apply the same tone to author queries, review comments and explanatory replies. Explain the scientific reason and necessary repair respectfully, without blunt or forceful corrections. Wording such as “A useful distinction here was…” or “This interpretation would benefit from clarifying…” can introduce a qualification when it fits the evidence. Keep material limitations and needed corrections clear.

Use neutral, concise and descriptive subsection names that identify the topic or analysis without evaluative claims. Titles such as “Regional evaluation” or “Transfer assessment” describe what was examined. Preserve the requested heading hierarchy and formatting.

## Conclusions and descriptions of papers

Always write Conclusion sections and descriptions or summaries of papers in past tense, whether describing this study or cited work. Use verbs such as “developed”, “evaluated”, “found”, “showed” or “suggested”, retaining the evidence's actual certainty. Apply this to descriptions in abstracts, introductions, related work, captions and supporting summaries. Frame implications as what the completed study established or suggested. Describe future work as what the paper proposed or identified, preserving the distinction between completed and planned work.

## Claims and language

Use active or passive voice according to the scientific object in focus. Keep one term per defined concept and explain specialist terminology where readers need it.

Preserve every numerical result, effect size, reference case, evaluation condition and scientific distinction. Keep the claim's calibrated uncertainty. A favourable estimate can leave the direction unresolved, and an unresolved difference does not establish equivalence.

Keep numerical uncertainty and conditions that determine a result's meaning beside the result. Concentrate broader limitations, exclusions and scope qualifications neutrally in the appropriate Discussion or Scope section. Consolidate repeated caveats without deleting material adverse evidence or weakening the supported finding. Each result statement must remain accurate on its own.

Retain the user's established vocabulary preference in [banned_words_phrases.txt](banned_words_phrases.txt). Read it when drafting or revising manuscript prose and avoid its entries, matching complete words or phrases case-insensitively. Scan changed prose, captions, headings, tables, and author-facing notes; preserve protected text, quotations, official names, code, identifiers, and bibliography metadata, and report necessary retained exceptions. This explicit preference is separate from judging scientific clarity or authorship, and later user instructions take precedence.

Check grammar, spelling, possessives, agreement, duplicate words, and punctuation after conceptual edits. Include in-scope captions, headings, and table labels. Read the intended accepted text when revision markup is present, then finish with a continuous contextual read; regex matches and successful compilation cannot establish coherence.

## Optional specialised support

For a dedicated technical prose review, `proofread-technical-prose` provides editing procedures and worked examples. For sustained weather and climate writing, [corpus style](corpus_style.md) and `author_profile/voice_profile.md` supply domain conventions. Select a named author overlay only when requested or appropriate for a new draft. See [project planning](project_planning.md#select-a-voice).
