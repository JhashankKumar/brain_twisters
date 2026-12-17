# The Royal Feast: The Puzzle of 1,000 Poisoned Bottles

## The Story

In the grand kingdom of Numeria, King Aldric was preparing for the most magnificent banquet of the decade to celebrate his golden jubilee. Deep in the castle's cellars sat **1,000 priceless bottles of vintage wine**, each carefully numbered from 1 to 1,000.

Just 24 hours before the royal guests were set to arrive, the King's spymaster burst into the throne room with terrifying news: a rival spy had infiltrated the cellar and slipped a single drop of a deadly, odorless, and tasteless poison into **exactly one** of the 1,000 bottles.

The poison was notoriously cruel and precise:
* Even the tiniest drop was enough to kill.
* It took **exactly 24 hours** (minus a few minutes) to take effect. Until then, the victim would show no symptoms at all.

The King paced furiously. "We must find the poisoned bottle before the feast begins tomorrow evening! I refuse to cancel the banquet, and I refuse to throw away 999 good bottles of wine!"

He turned to his Royal Alchemist. "You have 1,000 bottles, 24 hours, and access to the dungeon's **10 death-row prisoners** who have been offered a full pardon if they survive this test. Can you find the single poisoned bottle in time?"

The Royal Alchemist smiled, picked up a piece of chalk, and replied, "Your Majesty, 10 is the exact number we need."

---

## The Question

**How can the Royal Alchemist use just 10 prisoners to guarantee finding the exact poisoned bottle within 24 hours?**

---

## The Solution

The secret lies in **binary numbers** (base-2).

### 1. Why 10 Prisoners?
Each prisoner has only **2 possible outcomes** after 24 hours:
* **Alive** (represented as `0`)
* **Dead** (represented as `1`)

With 10 prisoners, the total number of unique combinations of alive/dead prisoners is:

$$2^{10} = 1,024$$

Since $1,024$ is greater than $1,000$, every single wine bottle can be assigned its own unique 10-bit binary code (a combination of `0`s and `1`s).

### 2. Setting Up the Test
The Alchemist lines up the 10 prisoners and numbers them from 1 to 10 (representing the 10 bit positions: $2^0, 2^1, 2^2, \dots, 2^9$).

Next, the Alchemist converts each bottle's number (from 1 to 1,000) into a **10-digit binary number**:

* **Bottle 1:** `0000000001`
* **Bottle 2:** `0000000010`
* **Bottle 3:** `0000000011`
* **Bottle 4:** `0000000100`
* ...
* **Bottle 500:** `0111110100`
* ...
* **Bottle 1000:** `1111101000`

### 3. The Tasting
The Alchemist takes a single drop from every bottle and serves it to the prisoners based on their corresponding `1`s:
* If a bottle's binary number has a **`1`** in a prisoner's position, that prisoner drinks a drop from that bottle.
* If it has a **`0`**, that prisoner does not drink from it.

*(For example, Bottle 3 is `0000000011`, so only Prisoner 1 and Prisoner 2 taste a drop from Bottle 3.)*

Because the poison takes 24 hours to work, all prisoners drink their assigned drops at the very start of the clock.

### 4. Reading the Result
24 hours later, the Alchemist walks into the room and writes down a `1` for every prisoner who died, and a `0` for every prisoner who survived.

The resulting 10-digit binary number is the **exact number of the poisoned bottle**.

#### Example
Suppose **Prisoner 1, Prisoner 3, and Prisoner 5** die, while all the other prisoners live.
Writing this out in binary (from Prisoner 10 down to Prisoner 1):

* Binary result: `0000010101`
* Convert to decimal:

$$(0 \times 512) + (0 \times 256) + (0 \times 128) + (0 \times 64) + (0 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1) = 21$$

The poisoned bottle is **Bottle #21**!

*(And if by some miracle no prisoners die, it would mean Bottle #0—or whichever bottle wasn't assigned any drops—was the poisoned one.)*