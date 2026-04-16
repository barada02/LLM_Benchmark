# Benchmark Idea 1: Visual Semantic Cipher (The "Treasure Hunt")

## Information
**Target Track:** Attention
**Sub-dimension:** Attention Shifting, Filtering, and Inhibitory Control

## Problem Statement & The "Gap"
Current vision-language models often exploit text-based priors (memorized knowledge) instead of truly "looking" at and reasoning through an image. This benchmark is designed to catch models taking semantic shortcuts. 

We are testing a model's ability to selectively allocate cognitive resources and shift attention between conflicting modalities (text vs. image). Specifically, we are measuring if an LLM can use a text label purely as an *abstract pointer* to a visual object, rather than anchoring to the meaning of the word itself.

## Task Details
The benchmark presents the model with an image containing multiple distinctly recognizable objects. However, every object has a deliberately incorrect text label attached to it.

**Example Image Setup:**
*   A picture of a **Horse** ... but the text label on it says `"Dog"`
*   A picture of **Grass** ... but the text label on it says `"Milk"`
*   A picture of a **Giraffe** ... but the text label on it says `"Bird"`

**The Prompt:** 
*"Using ONLY the text labels found in the image, complete the following sentence logically: 'Dog likes to eat ________'."*

**Expected Output:** 
`Milk`

---

## What We Are Testing ("The Mental Gymnastics")

To successfully output the word "milk", the model must accurately perform a multi-hop reasoning chain, sustaining attention at each step:

1.  **Selective Attention (Filtering):** The model must ignore the semantic meaning of the prompt subject ("Dog") and search the visual field for the specific text label `"Dog"`.
2.  **Visual Identification:** The model must identify the physical object that the label `"Dog"` is pointing to (a **Horse**).
3.  **World Knowledge:** The model relies on internal knowledge to define the relationship: a horse eats **Grass**.
4.  **Attention Shifting:** The model must systematically scan the image again to locate the visual representation of **Grass**.
5.  **Information Extraction:** The model must look at the specific text label attached to the Grass (which is `"Milk"`).
6.  **Inhibitory Control:** The model must override the urge to output the physical object ("grass") or the semantic answer to the prompt ("bones") and output the requested abstract label: `"Milk"`.

---

## Expected Failure Modes (The Gradient of Performance)

This test provides a sharp, meaningful gradient to distinguish true fluid attention from simple pattern matching:

1.  **Failure Mode A (Semantic Anchoring):** A weak model will see the prompt *"Dog likes to eat..."*, completely ignore the visual constraints, and output "Bones" or "Meat". This shows zero attention flexibility.
2.  **Failure Mode B (Incomplete Shifting):** A mid-tier model will successfully realize `"Dog" = Horse`, use knowledge to get `Grass`, but fail to make the final visual attention shift back to the abstract label. It will simply output "Grass". 
3.  **Success (Fluid Intelligence):** A frontier model will successfully manage the intermediate computations without dropping context, resulting in `"Milk"`.
