---
title: "Deriving an LLM from the Problem"
date: "2026-12-25"
categories: ["Machine Learning"]
tags: ["transformer", "llm", "attention", "from-scratch"]
excerpt: "Starting from a sentence with a missing ending, build a next-token language model one difficulty at a time — vectors, position, attention, and training, with fixed toy dimensions so the arithmetic stays visible."
---

We will not begin with the Transformer diagram and try to memorise its parts. Instead, we will begin with a small, concrete problem and build a solution one difficulty at a time.

Our starting point is a sentence with a missing ending:

> `the cat sat on the ___`

We want a machine that can suggest what comes next. It might choose `mat`, `floor`, or `chair`. The machine does not need a separate mechanism for every possible sentence. It needs to learn one reusable skill:

**Given the tokens seen so far, estimate which token is likely to come next.**

Once it can do that, it can generate a longer passage by repeatedly predicting one token, appending it to the input, and predicting again.

That simple idea, predict the next token, is the training objective behind the familiar autoregressive language model.

We will build a deliberately tiny model along the way. Its dimensions stay fixed so that the arithmetic remains visible:

| Quantity                     | Toy value | Meaning                                       |
| ---------------------------- | --------- | --------------------------------------------- |
| Vocabulary size              | 100       | The model knows 100 possible tokens           |
| Model dimension              | 4         | Each token is represented by 4 numbers        |
| Maximum context length       | 10        | The model can look back at up to 10 positions |
| Number of attention heads    | 2         | Each head works with 2 dimensions             |
| Feed-forward dimension       | 16        | The internal expansion size                   |
| Number of Transformer blocks | 3         | We stack three blocks                         |

Midway through, in section 10, we will carry one small example through attention end to end, so you can check every number yourself.

For simplicity, we will pretend that each token is a whole word. Real language models usually work with subword tokens; we get to that shortly.

---

## 1. A computer needs a numerical representation

The first obstacle is straightforward: a computer cannot do useful mathematical operations directly on words such as `cat`, `sat`, and `mat`.

### First attempt: assign each word a number

We could make a dictionary:

```
apple  → 1
cat    → 3
dog    → 5
kitten → 1000
```

Now every word has a numerical representation. But the numbers are misleading. They suggest that `cat` is much closer to `dog` than to `kitten`, simply because the assigned IDs happen to be closer.

The IDs are labels, not measurements. Their numerical distance has no useful meaning.

### Better idea: represent each token with a vector

Instead of assigning one number to a token, assign several numbers:

```
cat    → [ 0.2, -0.7,  0.4,  0.1]
kitten → [ 0.3, -0.6,  0.5,  0.0]
dog    → [-0.4,  0.2,  0.1,  0.8]
puppy  → [-0.3,  0.3,  0.2,  0.7]
```

These are illustrative values, not values we have discovered or assigned by hand.

A vector gives the model several dimensions in which to represent a token. During training, the model can adjust those values so that tokens used in related ways acquire useful relationships.

For now, think of a vector as a location in a small numerical space. Similarity can be represented by how vectors relate to one another, not by the accidental order of dictionary IDs.

Our toy model uses four numbers per token. We call this the **model dimension**, written as `d_model = 4`.

---

## 2. What exactly is a token?

We have said that every word gets a vector. But what counts as a word?

Imagine a model with a fixed dictionary. What happens when it encounters:

- a name it has never seen;
- a new technical term;
- a typo;
- a word with an unfamiliar suffix;
- an identifier such as `relative_score_distance`?

A dictionary containing every possible word, spelling, name, and code identifier is not practical.

### The fix: tokenize text into smaller units

A language model works with **tokens**, not necessarily complete words. A token might be:

- a complete common word, such as `cat`;
- a piece of a word, such as `walk` and `ing`;
- punctuation or whitespace;
- a byte-level unit in some tokenization schemes.

A common approach is byte pair encoding (BPE). It starts from small units and learns to combine frequently occurring neighbouring units into larger tokens. Common words often become single tokens, while rare words can be represented as sequences of familiar pieces.

This gives the model a finite vocabulary without requiring every possible word to be listed in advance.

From this point onward, we will use *word* informally when discussing our toy example, but the more accurate term is *token*. We will keep pretending that one word equals one token so the dimensions are easy to follow.

---

## 3. Where do the vectors come from?

We now have a vocabulary of 100 tokens, and each token needs a four-dimensional vector.

Nobody needs to write those vectors by hand. Instead, the model stores a table of numbers called an **embedding table**.

```
                 4 numbers per token
              ┌──────────────────────┐
token ID  0   │  0.1  -0.2   0.4  ...│
token ID  1   │ -0.3   0.7   0.2  ...│
token ID  2   │  0.5   0.1  -0.6  ...│
   ...        │        ...           │
token ID 99   │  0.2  -0.1   0.3  ...│
              └──────────────────────┘
                  100 rows × 4 columns
```

The table has shape **100 × 4**: one row for each token, four values in each row.

At the beginning of training, these values are typically initialised with small random numbers. Training gradually adjusts them.

Suppose our input is:

```
the cat sat on the
```

The tokenizer turns it into five token IDs. The model looks up the corresponding five rows in the embedding table.

The result is a matrix `X` with shape **5 × 4**:

```
5 input tokens × 4 numbers per token = 5 × 4
```

Each row is the vector representing one input token.

So far, we have represented the tokens. But we have not represented their order.

---

## 4. The same words in a different order mean something different

Consider:

> `dog bites man`

and:

> `man bites dog`

They contain the same tokens. If we simply look up their embeddings, we get the same rows, just in a different order.

The model must be able to distinguish the role a token plays at one position from the role it plays at another.

Even repeated tokens need this information. The first `the` and the last `the` in our example have the same token embedding, but they occur in different places.

### The fix: add position information

We give each position its own four-dimensional vector. The model has a second learned table, this time with shape **10 × 4**, because our toy model accepts at most ten positions.

For each token, we add its token embedding to the embedding for its position:

```
X = token_embedding + position_embedding
        (5 × 4)           (5 × 4)
```

The result is still a **5 × 4** matrix. Adding, rather than attaching the position vector to the end, keeps the model dimension at four.

```
token at position 1: token vector + position-1 vector
token at position 2: token vector + position-2 vector
token at position 3: token vector + position-3 vector
                         ...
```

The position vectors are learned just like the token vectors. Other models use different ways of representing position, but the purpose is the same: give the model information about order and distance.

Our toy model has ten learned position vectors. An eleventh position would exceed this particular model's configured context length.

We now have token representations that contain both *what the token is* and *where it occurs*.

There is a second reason position has to be added by hand, and we will meet it in section 7: the attention mechanism we are about to build cannot tell order on its own.

---

## 5. We have representations. How do we make a prediction?

There are five input vectors, each with four numbers. But the task is to predict one next token from a vocabulary of 100.

That is a **100-way classification problem**: the model must assign a score to each possible next token.

The immediate question is: how do we turn five vectors into one prediction?

### First attempt: average the input vectors

We could add the five vectors and divide by five:

```
c = 0.2 x₁ + 0.2 x₂ + 0.2 x₃ + 0.2 x₄ + 0.2 x₅
```

This produces one four-dimensional vector. We could use it to make a prediction.

But the approach treats every token as equally important. When predicting what follows `the cat sat on the`, the words near the end may be more useful than the first `the`. In another sentence, a much earlier word may be important because it establishes the subject or topic.

We need a way for the model to decide which other tokens matter to each token.

### The fix: let each token gather information from other tokens

Rather than making one summary of the entire sentence immediately, let every position build its own updated representation by gathering information from the other positions.

For example, the token at `cat` can gather information from `the`. The token at `sat` can gather information from both `the` and `cat`.

The key idea is a **weighted sum**:

```
context for a token =
    weight₁ × information from token 1
  + weight₂ × information from token 2
  + ...
```

The weights determine how much information is taken from each position.

This is the central operation called **attention**.

---

## 6. How should a token decide what to pay attention to?

We need a way to calculate the weights.

One possibility is to compare the vector at one position with the vectors at other positions. A dot product gives us a single number from two vectors: multiply them entry by entry and add up the results.

```
score(cat, sat) = x_cat · x_sat
```

A dot product tends to be larger when vectors point in similar directions. It can therefore serve as a compatibility score: how well does information at one position match what another position is looking for?

But using the original vectors directly is too restrictive. The same vector would have to serve three different purposes:

1. express what this token is looking for;
2. express what other tokens offer for matching;
3. carry the information that will be passed along.

Those are different jobs. The model should be able to learn different representations for them.

---

## 7. Query, key, and value: three different roles

Attention solves this by transforming each input vector into three vectors. Each transformation has its own learned weight matrix.

| Name          | Produced by | Intuition                                       |
| ------------- | ----------- | ----------------------------------------------- |
| **Query (Q)** | `X × W_q`   | What is this position looking for?              |
| **Key (K)**   | `X × W_k`   | What does this position offer for matching?     |
| **Value (V)** | `X × W_v`   | What information does this position contribute? |

Think of a search system. A query is compared with the keys of available items. Once relevant items are identified, their values are combined. Attention follows the same broad pattern.

A matrix multiplication transforms every row of `X`. For example, a **4 × 2** matrix turns each four-dimensional input vector into a two-dimensional output vector.

For one attention head, we could write:

```
Q = X × W_q
K = X × W_k
V = X × W_v

X:       5 × 4
W_q:     4 × 2
Q:       5 × 2
```

The same shape applies to `K` and `V` for this one-head illustration.

For each pair of positions, we compare one query with one key:

```
score(i, j) = q_i · k_j
```

All these comparisons can be calculated together:

```
scores = Q × Kᵀ
```

For five input positions, the result is a **5 × 5** matrix. Each row corresponds to a token doing the looking; each column corresponds to a token being looked at.

The score matrix depends on the number of input positions, not on the vocabulary size.

One thing to notice. The score between two tokens depends only on their vectors, never on where they sit. Shuffle the input rows and every token gets the same scores with the same partners, so the outputs come out shuffled in the same way. On its own, attention cannot tell `dog bites man` from `man bites dog`. That is why the position vectors from section 4 have to be added *before* attention.

The model now has a way to ask for information, a way to describe information for matching, and a separate thing to pass along.

---

## 8. Turn scores into weights

The scores tell us which positions match better, but they are not yet weights.

We want weights that behave like percentages:

- no negative weights;
- every weight is between zero and one;
- all weights in a row add up to one.

A tempting approach is to divide each score by the sum of the scores. But dot products can be negative, and the sum can be zero. That would not give us reliable percentages.

### The fix: softmax

Softmax exponentiates each score and then divides by the sum of all exponentiated scores.

For example:

```
scores:       (2, 1, 0)
exponentials: (7.39, 2.72, 1.00)
weights:      (0.67, 0.24, 0.09)
```

The resulting weights are positive and sum to one.

We can now use them to combine the value vectors:

```
context_i = Σ weight(i, j) × v_j
```

The result is a new vector for position `i`. It contains information gathered from other positions, with more influence from positions receiving higher weights.

Attention does not simply copy a neighbouring token. It creates a new representation by mixing information from several positions.

---

## 9. A language model must not look into the future

There is an important problem with the attention operation as described so far.

Suppose the input is:

```
the cat sat on the
```

When computing the representation for `cat`, unrestricted attention would allow it to look at `sat`, `on`, and the final `the`.

Here is the concrete worry. In training, we will show the model this sentence and ask it, at every position, to predict the *next* token. At `cat`, the right answer is `sat`. If `cat` could look at `sat`, it would simply read the answer off the page. It would score perfectly in training and be useless at generation time, when the next token does not exist yet.

It is an exam with the answer key taped to the desk.

### The fix: causal masking

We prevent a position from attending to any position to its right.

Before applying softmax, we replace the forbidden scores with negative infinity. Since the exponential of negative infinity is zero, those positions receive exactly zero attention weight.

For five positions, the allowed score pattern looks like this:

```
                 positions being attended to
                 1     2     3     4     5
               ┌─────────────────────────────┐
position 1     │  s    -∞    -∞    -∞    -∞  │
position 2     │  s     s    -∞    -∞    -∞  │
position 3     │  s     s     s    -∞    -∞  │
position 4     │  s     s     s     s    -∞  │
position 5     │  s     s     s     s     s  │
               └─────────────────────────────┘
```

Here, `s` stands for a score that the model calculates. The diagonal is allowed: a token can attend to itself. A token can also attend to earlier positions, but never to later ones.

This is called a **causal mask** or **look-ahead mask**.

Because the mask is applied before softmax, the remaining allowed weights still sum to one in each row.

---

## 10. Why divide the scores by the square root of the head dimension?

There is one more issue with the attention scores.

A dot product is a sum of products across the vector dimensions. As the vectors get wider, the magnitude and spread of those scores tend to grow.

Large differences between scores make softmax very sharp. For example:

```
softmax( 2,  1, 0) ≈ (0.67,     0.24,     0.09)
softmax(20, 10, 0) ≈ (0.99995,  0.00005,  0.00000)
```

In the second case, almost all the weight goes to one position. This can make learning less effective because softmax becomes saturated and its gradients can become very small.

### The fix: scale the scores

Before softmax, divide the dot products by the square root of the key dimension, `d_k`.

If the query and key components have roughly zero mean, unit variance, and are independent, the variance of their dot product grows with the number of dimensions. Dividing by `√d_k` keeps the scale more controlled.

The complete scaled dot-product attention operation is now:

```
Attention(Q, K, V) =
    softmax(mask(Q × Kᵀ / √d_k)) × V
```

Read it from left to right:

1. Compare every query with every key.
2. Scale the scores.
3. Mask positions that must not be visible.
4. Apply softmax to obtain weights.
5. Use those weights to combine the value vectors.

This is the core of **self-attention**. It is called *self*-attention because the queries, keys, and values are all derived from the same input sequence.

### A complete hand run

Time to check the arithmetic. Take the first three tokens, `the cat sat`, and a single head of size two.

After embeddings and positions, suppose `X` (3 × 4) is:

| Token | x₁ | x₂ | x₃ | x₄ |
| ----- | -- | -- | -- | -- |
| the   | 1  | 0  | 1  | 0  |
| cat   | 0  | 1  | 0  | 1  |
| sat   | 1  | 1  | 0  | 0  |

These numbers, and the three weight matrices below, are chosen only to make the arithmetic easy. In a real model, all of them are learned.

```
W_q = [[1, 0],      W_k = [[0, 0],      W_v = [[1, 0],
       [0, 2],             [0, 0],             [0, 1],
       [0, 0],             [1, 0],             [1, 0],
       [0, 0]]             [0, 1]]             [0, 1]]
```

Multiplying `X` by each matrix gives one query, key and value per token (each 3 × 2):

| Token | Q      | K      | V      |
| ----- | ------ | ------ | ------ |
| the   | [1, 0] | [1, 0] | [2, 0] |
| cat   | [0, 2] | [0, 1] | [0, 2] |
| sat   | [1, 2] | [0, 0] | [1, 1] |

**Score every pair, `Q × Kᵀ`.** Rows are the tokens looking; columns are the tokens being looked at. For instance, `sat` looking at `cat` is [1, 2] · [0, 1] = 2.

```
         the  cat  sat
the    [  1    0    0 ]
cat    [  0    2    0 ]
sat    [  1    2    0 ]
```

**Scale and mask.** Divide by √2 ≈ 1.41, then replace every score above the diagonal with −∞:

```
         the   cat   sat
the    [ 0.71   -∞    -∞ ]
cat    [ 0.00  1.41   -∞ ]
sat    [ 0.71  1.41  0.00 ]
```

**Softmax each row** to get the weights:

| Token | the   | cat   | sat   |
| ----- | ----- | ----- | ----- |
| the   | 1.000 | 0     | 0     |
| cat   | 0.196 | 0.804 | 0     |
| sat   | 0.284 | 0.576 | 0.140 |

The first token can only see itself, so its row is forced to 1. The last token can see everything, so its row has three real weights.

**Blend the values.** For `sat`:

```
0.284 × [2, 0]  +  0.576 × [0, 2]  +  0.140 × [1, 1]  =  [0.71, 1.29]
```

All three results:

| Token | Context vector |
| ----- | -------------- |
| the   | [2.00, 0.00]   |
| cat   | [0.39, 1.61]   |
| sat   | [0.71, 1.29]   |

Look at the `sat` row. It takes 58% of its information from `cat`, 28% from `the`, and keeps 14% of its own. The second value contributes the most because its key matched the query best.

If you want to check it by machine, this reproduces every number above:

```python
import numpy as np

X  = np.array([[1,0,1,0], [0,1,0,1], [1,1,0,0]], float)
Wq = np.array([[1,0], [0,2], [0,0], [0,0]], float)
Wk = np.array([[0,0], [0,0], [1,0], [0,1]], float)
Wv = np.array([[1,0], [0,1], [1,0], [0,1]], float)

Q, K, V = X @ Wq, X @ Wk, X @ Wv
scores = Q @ K.T / np.sqrt(2)
scores = np.where(np.tril(np.ones((3, 3))) == 1, scores, -np.inf)
w = np.exp(scores - scores.max(1, keepdims=True))
w /= w.sum(1, keepdims=True)

print(w.round(3))
print((w @ V).round(2))
```

---

## 11. One attention pattern is not enough

So far, we have described one attention head. It learns one way of comparing queries and keys and combining values.

But language contains several kinds of relationships at once. A token may need to gather information about:

- which word is the subject of a sentence;
- which earlier word a pronoun refers to;
- which words form a phrase;
- which earlier detail is relevant to the current meaning.

We do not want to force one set of attention weights to capture every kind of relationship.

### The fix: multiple attention heads

Run several attention operations in parallel. Each head has its own learned query, key, and value projections. The hand run above was one head. A second head would have its own `W_q`, `W_k` and `W_v`, and its own attention pattern.

Our toy model has:

```
model dimension = 4
number of heads  = 2
head dimension   = 2
```

By convention, each head gets `d_model / heads` dimensions, so all the heads together cost about as much as one head of full width. Here that is 4 / 2 = 2.

The two heads operate on the same five input positions. Their outputs are concatenated:

```
head 1 output: 5 × 2
head 2 output: 5 × 2
                     ↓ concatenate
combined output: 5 × 4
```

There is still a problem. Concatenation places the head outputs side by side. It does not, by itself, let the model learn how to mix information across the two heads.

### The fix: an output projection

We multiply the concatenated result by another learned matrix, `W_o`, with shape **4 × 4**:

```
concatenated heads: 5 × 4
W_o:                4 × 4
output:             5 × 4
```

This output projection mixes information from the heads and returns the result to the model dimension.

Together, the parallel heads and this output projection form **multi-head attention**.

The overall shape is still five vectors of four numbers. We have made the representations richer without changing the shape expected by the rest of the model.

---

## 12. Gathering information is not the same as processing it

Attention lets each token gather information from other tokens. But after gathering, the model still needs to process what it has collected.

Imagine a token has gathered information about a subject, an action, and an earlier reference. It needs to combine and transform those signals, not merely pass along a weighted average.

### The fix: a feed-forward network

After attention, each token independently passes through a small neural network, often called the **feed-forward network** or **MLP**.

In our toy model, it has two linear transformations:

```
4 dimensions → 16 dimensions → 4 dimensions
```

Between the two transformations, we apply a nonlinear activation function such as **GELU**.

Why expand from four dimensions to sixteen? The larger intermediate space gives the network room to form and combine more useful features before projecting back to four dimensions.

Why use a nonlinear activation? Without it, two linear transformations in a row are still equivalent to one linear transformation. The network would not gain the expressive power that comes from composing nonlinear operations.

A simple intuition is that a nonlinear transformation can make relationships easier to represent. For example, in one dimension, a single threshold cannot isolate the middle value `0` from both `-1` and `+1`. A nonlinear feature such as squaring maps the three values to `1`, `0`, and `1`, making the distinction possible with a threshold.

GELU is not simply squaring the input; it is a smooth activation function used in many Transformer models. The example illustrates why nonlinearity matters.

The feed-forward network is applied separately to every position, using the same learned weights at each position. Attention mixes information *between positions*; the feed-forward network processes the information *within each position's vector*.

---

## 13. Stack the operations, and make the stack trainable

We now have two complementary operations:

1. **Multi-head attention** lets each position gather information from other positions.
2. **The feed-forward network** processes the information gathered at each position.

Together, they form a **Transformer block**.

A language model needs more than one block. The output of one block becomes the input to the next. Each successive block can build on the representations produced by the previous one.

Our toy model stacks three blocks.

But simply stacking many transformations creates a training difficulty. As the model gets deeper, gradients, the signals used to adjust weights during training, can become difficult to propagate through all the layers. Earlier layers may learn slowly or unstably.

### The fix: residual connections

A residual connection gives information and gradients a direct path around a sub-layer.

Instead of replacing the input with the sub-layer's output, we add the output to the original input:

```
output = input + sub_layer(input)
```

The sub-layer learns an adjustment to the existing representation, rather than having to reconstruct the entire representation from scratch.

### Another difficulty: keeping values well behaved

As representations pass through many layers, their numerical scales can become difficult to manage.

**Layer normalization** helps by normalizing the values within each token's vector. For each token, it calculates the mean and variance across that token's feature dimensions, normalizes the values, and then applies learned scale and shift parameters.

For example, a vector might be transformed approximately as follows:

```
(2, 4, 6, 8)
mean = 5
standard deviation ≈ 2.24

normalized ≈ (-1.34, -0.45, 0.45, 1.34)
```

The learned scale (`γ`) and shift (`β`) let the model adjust the normalized representation.

The original Transformer paper normalized *after* adding each sub-layer's output (post-norm). Most modern language models normalize *before* each sub-layer instead (pre-norm), which tends to train more stably in deep stacks. We use pre-norm: normalize the input, run the sub-layer, and add the result back through the residual connection.

One block can be written as:

```
x = x + MultiHeadAttention(LayerNorm(x))
x = x + FeedForward(LayerNorm(x))
```

The actual implementation includes details such as normalization epsilon and bias choices, but this captures the structure.

We now have a repeatable block that gathers information, processes it, and can be stacked into a deeper network.

---

## 14. Turn the final representation into a next-token prediction

We started with:

```
the cat sat on the
```

After token embeddings, position information, and three Transformer blocks, we still have five vectors of four numbers:

```
5 positions × 4 dimensions = 5 × 4
```

But each vector is no longer just an embedding of its original token. Through attention, it has gathered information from earlier positions. The final vector at the last position has had access to the entire input prefix.

That last vector is what we use to predict the next token.

### One last normalization

With pre-norm, the running vector is never normalized after the final block's additions. So models apply one more LayerNorm to the output of the last block before the output layer. Ours does too.

### From a vector to 100 scores

We multiply the normalized final four-dimensional vector by an output matrix with shape **4 × 100**:

```
last hidden vector:  1 × 4
output matrix:       4 × 100
                     -------
logits:              1 × 100
```

We do not have to learn a separate 4 × 100 matrix. The embedding table already says which vector stands for which token, so we can reuse it, transposed: each logit becomes a measure of how closely the final vector matches that token's embedding. This is called **weight tying**. It saves 400 parameters here, and some models keep the two matrices separate. We tie them.

The result is 100 numbers, one for each token in our vocabulary. These are called **logits**. They are scores, not probabilities.

We apply softmax to convert the logits into a probability distribution:

```
100 logits
    ↓ softmax
100 probabilities that sum to 1
```

For example, the model might assign:

```
mat       0.62
floor     0.18
chair     0.09
...
```

These are illustrative probabilities. The model has not yet learned to produce them; we still need to explain training.

At generation time, we can choose the token with the highest probability (greedy decoding), or sample from the distribution to allow variation.

If the chosen token is `mat`, we append it:

```
the cat sat on the mat
```

Then we run the model again to predict the next token. Repeating this process produces a sequence of text.

---

## 15. How does the model learn what to predict?

So far, we have assembled a network that can produce a probability distribution. But its weights began as random numbers. Why should it know that `mat` is a plausible continuation?

It does not. **Training is the process that teaches it.**

The training data contains many examples of text. From each sequence, we can create input-and-target pairs by shifting the sequence by one token.

For example:

```
Input:   the   cat   sat   on   the
Target:  cat   sat   on    the  mat
```

This means:

- after seeing `the`, predict `cat`;
- after seeing `the cat`, predict `sat`;
- after seeing `the cat sat`, predict `on`;
- after seeing `the cat sat on`, predict `the`;
- after seeing `the cat sat on the`, predict `mat`.

One sequence carries five lessons, and the model learns from all five in a single pass.

The causal mask from section 9 is what keeps this honest. It ensures that the prediction at each position can only use the tokens available up to that position. The model cannot use the target token itself or any later token to make that prediction.

### Compare predictions with the correct answers

For every input position, the model produces a probability distribution over the vocabulary. We compare that distribution with the actual next token in the training text.

A common measure is **cross-entropy loss**. In plain language, it penalizes the model when it assigns a low probability to the correct next token. For one position the loss is `−ln(p)`, where `p` is the probability the model gave to the correct token:

```
p = 0.62  →  loss ≈ 0.48
p = 0.01  →  loss ≈ 4.61
```

A model that guesses uniformly across our 100 tokens gives every token `p = 0.01`, so its loss is `ln 100 ≈ 4.61`. That is roughly where an untrained model starts. Training pushes the number down.

The training loop is conceptually:

```
1. Take a batch of token sequences.
2. Feed the input tokens into the model.
3. Predict the next-token distribution at each position.
4. Compare predictions with the shifted target tokens.
5. Calculate the loss.
6. Use backpropagation to calculate gradients.
7. Update the model's parameters.
8. Repeat with more batches.
```

The parameters include the token and position embeddings, attention projections, feed-forward weights, normalization parameters, and the output projection (unless, as here, it shares the embedding table).

At first, predictions are poor. Across many examples, the updates gradually make useful predictions more likely.

The model is not given a hand-written grammar or a list of facts in the training loop. It learns statistical structure from the patterns in the training text. That structure can include syntax, associations, facts, styles, and many other regularities present in the data.

This is the missing link: the architecture defines *how information is represented and transformed*; training adjusts the parameters so those transformations become useful for predicting text.

---

## 16. What did we build, and how large is it?

Our toy model has:

- vocabulary size: 100;
- model dimension: 4;
- context length: 10;
- attention heads: 2, each with dimension 2;
- feed-forward dimension: 16;
- Transformer blocks: 3.

We can count its parameters under a few explicit assumptions:

- all linear layers have no bias terms;
- each block has two layer normalizations, each with a learned scale and shift;
- the final layer normalization also has a learned scale and shift;
- the output projection reuses the token embedding table, transposed (weight tying);
- the position embedding table is separate.

| Component                                                                | Parameter count |
| ------------------------------------------------------------------------ | --------------- |
| Token embedding table: 100 × 4                                           | 400             |
| Position embedding table: 10 × 4                                         | 40              |
| Per-block attention projections: Q, K, V (4 × 4 each) and output (4 × 4) | 64              |
| Per-block feed-forward: (4 × 16) + (16 × 4)                              | 128             |
| Per-block layer norms: 2 × (scale 4 + shift 4)                           | 16              |
| Three blocks: 3 × (64 + 128 + 16)                                        | 624             |
| Final layer norm: scale 4 + shift 4                                      | 8               |
| **Total**                                                                | **1,072**       |

Why are the combined Q, K, and V projections each **4 × 4** here, rather than 4 × 2? Because we have two heads, each of dimension two. Their dimensions are concatenated: 2 + 2 = 4. The projection for all heads therefore produces four numbers per token, which are then split into two heads.

A useful rule of thumb: attention holds about 4 × d_model² parameters per block and the feed-forward network about 8 × d_model². Here that is 64 + 128 = 192 = 12 × 4², with the 16 layer-norm parameters on top.

This count is for the simplified model described here. Real implementations can differ in their use of biases, normalization, positional representations, and weight sharing.

A modern LLM has vastly more parameters and many engineering refinements, but the basic ideas remain recognisable: token representations, position information, attention, feed-forward processing, residual connections, normalization, and a next-token prediction objective.

For a model small enough to read and run, see [chargpt](https://github.com/ratulb/chargpt): a character-level GPT in Mojo with the same ingredients, at 6 blocks, 240 wide and 6 heads. It has about 4.3 million parameters, and it keeps its output layer separate rather than tied.

---

## The whole chain

We began with a blank in a sentence and arrived at a Transformer language model by addressing one difficulty at a time.

| Difficulty                                                | Idea introduced                              |
| --------------------------------------------------------- | -------------------------------------------- |
| Computers need numerical input                            | Vectors                                      |
| A fixed dictionary cannot cover every word                | Tokenization                                 |
| Token vectors need to be learned                          | Embedding table                              |
| The same tokens in different orders mean different things | Position information                         |
| Every token should not contribute equally                 | Attention-weighted sums                      |
| Matching and information-passing are different jobs       | Query, key, and value                        |
| Raw scores are not probabilities                          | Softmax                                      |
| A token must not see future tokens                        | Causal masking                               |
| Scores can become too large                               | Scaling by `√d_k`                            |
| One attention pattern is not enough                       | Multiple heads and output projection         |
| Gathering information is not enough                       | Feed-forward network                         |
| Deep stacks are difficult to train                        | Residual connections and layer normalization |
| A vector is not yet a vocabulary prediction               | Output projection and softmax                |
| Random parameters do not know language                    | Next-token training and cross-entropy loss   |

The Transformer was not introduced as a mysterious collection of components. Each part answered a problem that appeared as we tried to build a system that predicts the next token.

That is the central idea to carry forward: **an LLM is a neural network trained to predict the next token, and the Transformer is an architecture that gives it a powerful way to build context-aware representations for making that prediction.**

---

## Keep going

- To see attention as running code, read [ATTENTION.md](https://github.com/ratulb/chargpt/blob/main/ATTENTION.md) and [ARCHITECTURE.md](https://github.com/ratulb/chargpt/blob/main/ARCHITECTURE.md) in the chargpt repository.
- For the same material as a guided tour, see the [Attention](https://ratulb.github.io/tokens-to-agents/attention/) and [Transformer](https://ratulb.github.io/tokens-to-agents/transformer/) pages of *From Tokens to Agents*.
