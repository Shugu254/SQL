## Top Competitors


Link: [Hackerrank](https://www.hackerrank.com/challenges/full-score/problem?isFullScreen=true)


Difficulty : medium
DB Engine : MySQL

*********

## Intuition

Join Hackers, Submissions, Challenges, and Difficulty tables.
Check where the submission score equals the challenge's maximum score (s.score = d.score).
Count how many different challenges each hacker fully solved.
Keep only hackers who fully solved more than one challenge.
order by:
Number of fully solved challenges (descending)
Hacker ID (ascending)
## Solution

```SQL
SELECT h.hacker_id, h.name
FROM Hackers h
JOIN Submissions s
ON h.hacker_id = s.hacker_id
JOIN Challenges c
ON s.challenge_id = c.challenge_id
JOIN Difficulty d
ON c.difficulty_level = d.difficulty_level
WHERE s.score = d.score
GROUP BY h.hacker_id, h.name
HAVING COUNT(DISTINCT s.challenge_id) > 1
ORDER BY COUNT(DISTINCT s.challenge_id) DESC, h.hacker_id ASC;

```