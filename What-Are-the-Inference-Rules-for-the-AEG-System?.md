## I Don't Like Rules!
Too bad! [Rules of inference](https://en.wikipedia.org/wiki/Rule_of_inference) are relations that unambiguously dictate how statements are manipulated in a logic. They help you reach useful conclusions about some statement's truth.

## Adding and Deleting Double Cuts
This rule of inference states that you may introduce two cuts around any other node and also remove two cuts around any node, so long as the exterior cut only has one cut as a child.

Since A and ¬(¬A) evaluate to the same truth values for the same assignment of truth values to A, the two are logically equivalent. Therefore, wherever you see some statement form, you may double negate it and maintain the same truth or falsity when evaluating the form. And, since cuts are the AEG System's symbol for negation...

We can introduce double cuts and delete them! 

## Iterating and Deiterating Atoms
Iteration states that you may copy one atom and paste it anywhere inside the same AEG, but not outside. Likewise, Deiteration states that you may delete an atom so long as that atom is also in a shallower cut level of the same AEG. ***If you do not desire an explanation, stop reading here, before it's too late.***

This rule is difficult to wrap your head around. Consider the following AEG.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/25e0840e-76a1-4a25-a073-9437c98bfcf7)

With what we've explained so far, this corresponds to, in propositional calculus, ¬(A ∧ ¬A). This truth table looks like the following.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/e8cb2130-3e1c-4f45-9828-e819ced8d69b)

Now, consider this next AEG. It was the same as the above AEG, but the Iteration inference rule was applied, in Proof Mode, to the outermost A atom. 

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/0575cd15-7c2e-45c2-88e6-0c924d80405d)

Let's look at this truth table now (Peirce My Heart team cannot legally be held responsible for any traumatic flashbacks.)

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/74554110-2feb-477b-8822-f5e42eb01abb)

Note that A ∧ A evaluates to the same truth value that A does. Adding or removing A ∧ A does not affect the truth of the statement, because A still became a conjunct with its negation, which, since all statement forms are conjuncts here, and one of them evaluates to **False**, the entire statement must evaluate to **False**.

Now, consider this next AEG. We have two different atoms here.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/24b6ee3a-a7b9-4603-a5ab-6eeeb5ced430)

And its truth table. Note that an empty cut surrounding The Sheet, which is by itself always **True**, means that we are negating truth, which is always **False**. 

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/bd636b58-29cf-440a-94ac-77a9bda6b220)

Consider this valid use of Iteration in Proof Mode on the above AEG, now.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/1ffc9307-4de5-4f67-879b-baabc52dd575)

And its truth table.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/c470163f-6eb0-4918-b6d1-e1001eddada3)

We reached a step where a statement letter and its negation are conjuncts again, as we did in the previous AEG.

Consider this following AEG, now.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/08ab2c19-57c2-4811-ac34-d994deaab070)

And its truth table.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/ae47f43e-819d-421a-b7bb-0b5246d36e90)

Let us now look at another valid use of Iteration. Again, we have used the Iteration inference rule in Proof Mode to produce this graph.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/d6faef8a-cfe1-4144-b598-c57f69256698)

And its truth table.

![image](https://github.com/RAIRLab/Peirce-My-Heart/assets/101666694/d6b83d28-16c5-4ebd-8a75-cc892e704d9e)

Note that, similar to the previous AEG with only A for atoms, we have also come to the same situation where we have some statement and its negation as conjuncts.

If you have no intention of digesting a couple textbooks, trust that the patterns holds here. Adding or removing this negated conjunct does not affect the evaluation of the AEG as a whole, so we may add and remove them as we please, as a valid inference rule.
(this probably needs work)

## Insertion
To be written...

## Erasure
To be written...