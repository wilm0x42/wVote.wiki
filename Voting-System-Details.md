# In a nutshell...
To determine the winner(s) of a competition, an admin runs the command `vote!getentryplacements` (which only works in DMs), yielding a list that looks something like this:
```
3 - wilm0x42 - This CAN'T Go Wrong (4.000000)
2 - Jesse - For Testing Purposes Only in A Minor (4.194444)
1 - A - At Least It's Better Than Google Forms (4.611111)
```
`<placement> - <user name> - <entry title> (<their combined score>)`

# How scores are determined
First, each submitted vote (a set of rankings, one for each voting category on each entry, all from one user), is normalized within the user's range of voting expression: essentially, this means that if the lowest score a voter gave to any entry was 2 stars, then all his votes will be "stretched," so that the lowest score given is evaluated as 1 star, and the highest score given is evaluated as 5 stars.

![](https://user-images.githubusercontent.com/26749441/113662159-87494c80-9675-11eb-826a-00816f4840e6.png)

This means that a voter that only gives 1-and-2-star ratings has just as much voting power as a voter that only gives 4-and-5-star ratings.

Once votes are normalized, we combine each category yield the total score: they are added with the following weighting, as of time of writing.

* Use of Prompt Theme: 30%
* Score Quality: 30%
* Overall Rating: 40%

# How rankings are determined
Using the scores we just calculated, we then rank each entrant using Bloc STAR Voting, as described here: https://electowiki.org/wiki/Bloc_voting

# Voting For Yourself
Voting for yourself is always a bit awkward, so to make things as ethically simple as possible, and _also_ to encourage voting, if you have an entry submitted in a week for which you are voting, then your vote will automatically set all your self-votes to 5 stars. You have no say in the matter, deal with it >:)

# vote!myresults
The statistics presented to an entrant by the DM-only command `vote!myresults` do not normalize votes, since the aim of that command is not to describe voters' opinion of an entry relative to others, but to describe voters' absolute opinion of an entry, on its own.