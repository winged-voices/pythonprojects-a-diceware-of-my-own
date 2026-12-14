# Python Projects: 
## A Diceware of My Own
### *Project Based Learning: Making A Diceware Generator*

Honestly this is all pretty baby Python learning, but I have found that I'm incredibly bad at (many things, really, but the two that matter here): 
1. Learning code via module, no matter how free
2. Not knowing passwords or having the little clicky joy of typing them in / trusting my password manager to just manage them and not fuck it up -- which is a good instinct for the important ones, I think, because they have gotten out of sync before.

Back a while ago, I made a word list based on some of my favorite books so that it'd be entertaining and memorable without being pre-planned (getting random words really adds to the fun). Cool, but a) at the time I didn't have the epubs so I used the Fandom Wiki, and b) it's kind of a pain to roll dice every time. Do you see this desk? (You don't, but I bet you can guess the problem.) 

And then I realized these are all problems I can solve with code. Pretty easy level code, I think. So! Here we are. Project based learning. And I already feel more motivated. 
Hopefully the repo will keep me accountable enough to do it while also encouraging me not to hyperfixate because people can (theoretically) see if I do it in one day :P 

So first: 
<details><summary>
<h3> Break Project Into Steps </h3><br>
<h4><i>What the code needs to do (click to view):</i></h4></summary>
1. **Get new words for a list:**
   
   *Why not? I have gripes and I might as well get practice with strings. So: extract approximately 8000 (7777, but might as well pull extras and assume some won't survive data cleaning) unique words from whatever texts I choose.*
   *Ideally, this would allow me to clean up some issues:*
   - Need stricter rules about capitalization and possessives
      - *(do I want capitals since there will be names in there? Do I want everything lowercase since it'll probably strip caps to scan anyway? Do possessives introduce automatic special characters or are they just asking for loss of unique bits if they duplicate the non-possessive?)*
     - similarly: hyphenated words *(similar to possessives: add special character vs potential duplication)* and similar words *(through and thorough, breath and breathe - things that could get mistyped easily)* 
   - Should set a min/max char length or passkeys end up too long
      - *(or at least for a certain number of words to let some long weird words through...?)*
   - (?) Filter with a slight preference for words that are used above average dictionary frequency in the text *(eg: if it was LOTR, things like "Nazgul" or "hobbit" which are present way over their standard frequency in just...writing, for obvious reasons)*
       - This is another Choice:  
         - Having ***mainly*** genre-specific words is breaking randomness, kinda; it's not hard to figure out my favorite books, so I ***want*** plenty of things like "her" and "by" or more complex but generic words like "dire" or "adjacent"
         - ***Buuut*** the whole point of not using the regular list is that this is both more memorable and more fun.
        - Perhaps we'll cross this bridge when I learn if I can even *do* this part. Without running it through an AI, because the whole point of the project is to *not* vibe code. It's the reference to a statistical norm that makes me think probably not but...?

2. ***Construct* the actual list**
   
      *i.e., put the words in a csv, or at least comma separate them.*

      *OR, if it's easier, make the code associate a randomized version of the list with values (first word = 11111, last word = 66666, etc) and then store the map somewhere; it doesn't have to be something I can easily parse **myself** as long as I can access it and it's something many available things can play with.*

4. **Randomize 5d6 rolls x (whatever # I decide on. What is it now, 6?)**

     *Yes, I know real dice are better, but part of the goal here is learning how to do different things.*

5. **Take roll results in order and find the word each one indicates.**
    - If I have time/patience, learn how to make it find the permutations of the dice rolls (12345, 13245, 13254, etc) and list those.
      *Minutely less random, more fun to see the options - and it means I'm not tempted to cherrypick word by word myself - they're only as altered as pulling 5 dice roll results from a hat and arranging them randomly on a table*.</details>
  
***

<details><summary>
 <h3>Modules or Something</h3> <br>
<h4><i>What I Need to Learn (click to expand):</i></h4>
</summary>
Yeah yeah, this part I consulted one of the AIs for. Because I haven't learned it yet. 
Sources recommended were mainly the main Python docs and Real Python. I'm sure there are a million places including here and various FreeCodeCamp-like places I can practice too. 

1. **Strip Punctuation and Caps and Split Text into Words**:
   - `open()` and similar for file handling
   -  Strings (`.lower()`, .split()` in particular) 
   -  Regex (`re`) to get rid of punctuation 

2. **Finding Unique Words and Filtering by Length/Frequency**
   - `set()` for finding unique collections 
   - `Counter` counts frequency/line *(this is probably noooot what I'm looking for with frequency but it'll be good to learn anyway)*
   - List Comprehensions  

3. **Enumerating:** 
   - ... `enumerate()` (*:O*) which loops over a list and gives #/word 
   - `(dict)` for storing `number: word` key/value pairs 

4. **Safe Random Numbers**
   - `secrets` NOT `random` - as that's for cryptography and is made to be safe for this kind of thing
     - `secrets.randbelow` rolls index #s
     - `secrets.choice` can pick at random from a list (*which is cool but doesn't teach me how to roll dice...which is kind of cool to know how to do and I feel like useful in other applications of random numbers*.)  

**QUIZ: Tiny Version**: 
- Hardcode a ***short*** paragraph as a string and print out a clean list of lowercase words with no punctuation
- Filter so only words between `(min_length)` and `(max_length)` are kept (etc as desired)
- Turn the filtered keys into #ed dictionary
- Write a `for` loop that runs x times for x words in your passphrase, generating a random number each time and using `join()` to put the words into a phrase.
</details>

**After the quiz, then just expand!** 

(The 'quiz suggestions there gave me a hint but...nothing I don't already know a little bit, and I mean. That's what learning is, is reading a lot of hints until you get how to do it. So. I'm not MAD I got a little spoiled by the suggested syllabus.) 
