DISCLAIMER: This text was written by me and formatted and committed using Claude, but the text was me, a human in flesh and bones and coffee!
# How To Improve Problem-Solving Skills

> *"Everything is a skill and hence can be learned."* — I do need to find a quote from someone famous in order to make that statement really hang some bells, don't I?

Anyways, during my small yet long trajectory with coding and programming since I was a kid, I have realized that it is important to know how to effectively solve problems. Now, this might seem like an obvious task, as this is a skill—it must be sharpened every day, and as any skill, thus it can be improved.

When I started doing problems on LeetCode, easy problems felt and still feel like they have been classified in the wrong difficulty category. This is most likely intentional. I assume that from an interviewer's POV, it is in their best interest to make hard problems that require logical solutions.

Now, I have been going on about this for a while, and I will, in my own words, do my best to actually explain what I have done in order to suck a little less in being smart.

---

## 1. Study: You cannot solve what you do not know

> *"Now bollocks, I knew that already, you think I am stupid?"*

No, of course not, neither do I assume you are. I will just, in my own words, try to describe really how important this is.

I know that in the age of AI, we can always delegate our thinking, but if you do so, you are teaching the AI, which may or may not be present in your interview, and you are not developing anything—you are becoming replaceable. 

You must be able to reason, but to first reason at a problem, we must be able to break it into something we can solve. I like to quote the book I read about algorithms in this being the **smallest possible case**:

1. **Write it down** on paper, notes, or code comments on how the code is supposed to behave.
2. **Be ready to write ugly code.** If you can solve the smallest case, then you can improve and remove duplication from there.
3. **Learn and study.** The solution may be simpler, and to find simple solutions, you need to learn and study.

### A Practical Example

Here is a good example: you are performing a task during an interview problem and you come across the need to find unique elements in a vector or remove duplicate members *(I will use C++ since I love C/C++)*:

Now you could brute-force your way through it, couldn't you? But is that elegant? No. However, a small read through C++ books or even StackOverflow could get you `std::unique`, which can then be called and used instead:

```cpp
std::vector<int> v{1, 2, 1, 1, 3, 3, 3, 4, 5, 4};
std::sort(v.begin(), v.end());
auto last = std::unique(v.begin(), v.end());
v.erase(last, v.end());
```

Now this is elegant, and you can explain to the interviewer that `last` will return an iterator, meaning if the vector is properly sorted, then `last`, `v.end()` can erase the needed members. Now, if we print the vector, we will only get unique members.

Complex problems, simple problems—problems will be solved faster and better if you expand your toolset.

---

## 2. Practice Every Day

Humans are not machines. Although we like to believe otherwise, our internal SSDs do not store information forever. If you practice every day, you might find new study topics, or you might get those data structures you only saw once in your college class in the back of your mind. 

Then you can use it over your work, your personal projects, and interviews. This means: get and sit to do one HackerRank problem every day—if not, at least 3 to 4 times a week.

It is important to, of course, intercalate it with actual study and your own personal projects, but HackerRank and LeetCode present you with problems that have requirements—not exactly like we would probably have in real life, but it is better than having you write your own requirements for your own software. 

Hence, it is important to practice. Practice makes perfect!

---

> **A quick note:** If, just like me, you are currently not a software engineer, please do practice every day. If you dream of becoming an engineer, you must be the different one in the market. You must be better than peers and be able to learn by yourself and improve. Unlike real engineers, you do not practice these skills `9/5`, so allow yourself a lot of time—all time you have available—to dive deep into it.
