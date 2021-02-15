Welcome to the kattis-problems wiki!

Problem a:
Last night when you went to sleep, you had a strange feeling that you may see the same day again. And your strange feeling came to bewhen you woke up, everyone seemed to think that it was yesterday morning! The same strange feeling came back in the evening.
When this pattern continued for days, you looked for help from a time wizard. The wizard says he can break you out of the time loop, but you must chant his spell. The wizard gives you a magic number, and you must count up to that number, starting at 1, saying “Abracadabra” each time.

Input consists of a single integer 𝑁 (1≤𝑁≤100).

Output the entire wizard’s spell by counting from 1
1 to 𝑁, giving one number and “Abracadabra” per line.

Sample input 1:
5

Sample output 1:
1 Abracadabra
2 Abracadabra
3 Abracadabra
4 Abracadabra
5 Abracadabra

Sample input 2:
10

Sample output 2:
1 Abracadabra
2 Abracadabra
3 Abracadabra
4 Abracadabra
5 Abracadabra
6 Abracadabra
7 Abracadabra
8 Abracadabra
9 Abracadabra
10 Abracadabra





Problem b:
Technology has greatly changed the field of biology in the last decade, since biological information can be digitized and analyzed by computer. One of the most basic analysis tasks is counting the number of occurrences (or near-occurrences) of a search string S inside of another string L that is at least as long as S.
For this problem, you are given pairs of strings S and L. Both strings contain only the uppercase characters A, G, C, and T. For each of the following types of search strings, count the number of times that type occurs as an exact substring of L:

Type 1: 𝑆, without any changes.
Type 2: All unique strings that can be made by deleting one character from 𝑆 (for example, AGC can become AG, AC, or GC).
Type 3: All unique strings that can be made by inserting one character in 𝑆 (for example, AG can become any of the following: AAG, GAG, CAG, TAG, AGG, ACG, ATG, AGA, AGC, or AGT).

Input:
The input contains up to 250 test cases, each of which is a line containing strings 𝑆 and 𝐿, separated by a single space. Each string consists only of the characters A, G, C, and T. The last test case is followed by a line containing a single zero.

Output:
For each test case, output the number of occurrences of Type 1, then Type 2, then Type 3.

Input sample:
AGCT AGCTAGCT
AAA AAAAAAAAAA
AGC TTTTGT
0

Output sample:
2 4 2
8 9 7
0 0 0


Problem c:
Kattis is taking one of her kittens out on several hiking trips, and they need to pack their backpacks. They have a number of items (tents, cooking equipment, food, clothing, etc.), and need to split the weight between them as evenly as possible. In case the weight can’t be split evenly, Kattis will carry the extra weight. Can you you help them split the items between them for each trip?

Input
Input contains of up to 150 hiking trips. Each trip is given as a line in the input. The line starts with 1≤𝑛≤20 1≤n≤20, the number of items they need to split. Then follows the weight of each item. The weights are all in the range of [100,600][100,600]grams. End of input is indicated by a line containing a single 0.

Output
For each trip, output the weights of the two backpacks. Output the weight of the backpack Kattis will carry first.

Sample input:
8 529 382 130 462 223 167 235 529
12 528 129 376 504 543 363 213 138 206 440 504 418
0

Sample output:
1344 1313
2181 2181

