# Corridor

Web exploitation and hashing

## View page source

Notice the HML hyperlinks to the doors, they look like hash values

	<area target="" alt="c4ca4238a0b923820dcc509a6f75849b" title="c4ca4238a0b923820dcc509a6f75849b" href="c4ca4238a0b923820dcc509a6f75849b" coords="257,893,258,332,325,351,325,860" shape="poly">
	<area target="" alt="c81e728d9d4c2f636f067f89cc14862c" title="c81e728d9d4c2f636f067f89cc14862c" href="c81e728d9d4c2f636f067f89cc14862c" coords="469,766,503,747,501,405,474,394" shape="poly">
	<area target="" alt="eccbc87e4b5ce2fe28308fd9f2a7baf3" title="eccbc87e4b5ce2fe28308fd9f2a7baf3" href="eccbc87e4b5ce2fe28308fd9f2a7baf3" coords="585,698,598,691,593,429,584,421" shape="poly">
	<area target="" alt="a87ff679a2f3e71d9181a67b7542122c" title="a87ff679a2f3e71d9181a67b7542122c" href="a87ff679a2f3e71d9181a67b7542122c" coords="650,658,644,437,658,652,655,437" shape="poly">
	<area target="" alt="e4da3b7fbbce2345d7772b0674a318d5" title="e4da3b7fbbce2345d7772b0674a318d5" href="e4da3b7fbbce2345d7772b0674a318d5" coords="692,637,690,455,695,628,695,467" shape="poly">
	<area target="" alt="1679091c5a880faf6fb5e6087eb1b2dc" title="1679091c5a880faf6fb5e6087eb1b2dc" href="1679091c5a880faf6fb5e6087eb1b2dc" coords="719,620,719,458,728,471,728,609" shape="poly">
	<area target="" alt="8f14e45fceea167a5a36dedd4bea2543" title="8f14e45fceea167a5a36dedd4bea2543" href="8f14e45fceea167a5a36dedd4bea2543" coords="857,612,933,610,936,456,852,455" shape="poly">
	<area target="" alt="c9f0f895fb98ab9159f51fd0297e236d" title="c9f0f895fb98ab9159f51fd0297e236d" href="c9f0f895fb98ab9159f51fd0297e236d" coords="1475,857,1473,354,1537,335,1541,901" shape="poly">
	<area target="" alt="45c48cce2e2d7fbdea1afc51c7c6ad26" title="45c48cce2e2d7fbdea1afc51c7c6ad26" href="45c48cce2e2d7fbdea1afc51c7c6ad26" coords="1324,766,1300,752,1303,401,1325,397" shape="poly">
	<area target="" alt="d3d9446802a44259755d38e6d163e820" title="d3d9446802a44259755d38e6d163e820" href="d3d9446802a44259755d38e6d163e820" coords="1202,695,1217,704,1222,423,1203,423" shape="poly">
	<area target="" alt="6512bd43d9caa6e02c990b0a82652dca" title="6512bd43d9caa6e02c990b0a82652dca" href="6512bd43d9caa6e02c990b0a82652dca" coords="1154,668,1146,661,1144,442,1157,442" shape="poly">
	<area target="" alt="c20ad4d76fe97759aa27a0c99bff6710" title="c20ad4d76fe97759aa27a0c99bff6710" href="c20ad4d76fe97759aa27a0c99bff6710" coords="1105,628,1116,633,1113,447,1102,447" shape="poly">
	<area target="" alt="c51ce410c124a10e0db5e4b97fc2af39" title="c51ce410c124a10e0db5e4b97fc2af39" href="c51ce410c124a10e0db5e4b97fc2af39" coords="1073,609,1081,620,1082,459,1073,463" shape="poly">

## Strip Tags 

I used ```pluma``` to strip the HTML tags and was left with this

        c4ca4238a0b923820dcc509a6f75849b c4ca4238a0b923820dcc509a6f75849b c4ca4238a0b923820dcc509a6f75849b coords=257,893,258,332,325,351,325,860 shape=poly>
        c81e728d9d4c2f636f067f89cc14862c c81e728d9d4c2f636f067f89cc14862c c81e728d9d4c2f636f067f89cc14862c coords=469,766,503,747,501,405,474,394 shape=poly>
        eccbc87e4b5ce2fe28308fd9f2a7baf3 eccbc87e4b5ce2fe28308fd9f2a7baf3 eccbc87e4b5ce2fe28308fd9f2a7baf3 coords=585,698,598,691,593,429,584,421 shape=poly>
        a87ff679a2f3e71d9181a67b7542122c a87ff679a2f3e71d9181a67b7542122c a87ff679a2f3e71d9181a67b7542122c coords=650,658,644,437,658,652,655,437 shape=poly>
        e4da3b7fbbce2345d7772b0674a318d5 e4da3b7fbbce2345d7772b0674a318d5 e4da3b7fbbce2345d7772b0674a318d5 coords=692,637,690,455,695,628,695,467 shape=poly>
        1679091c5a880faf6fb5e6087eb1b2dc 1679091c5a880faf6fb5e6087eb1b2dc 1679091c5a880faf6fb5e6087eb1b2dc coords=719,620,719,458,728,471,728,609 shape=poly>
        8f14e45fceea167a5a36dedd4bea2543 8f14e45fceea167a5a36dedd4bea2543 8f14e45fceea167a5a36dedd4bea2543 coords=857,612,933,610,936,456,852,455 shape=poly>
        c9f0f895fb98ab9159f51fd0297e236d c9f0f895fb98ab9159f51fd0297e236d c9f0f895fb98ab9159f51fd0297e236d coords=1475,857,1473,354,1537,335,1541,901 shape=poly>
        45c48cce2e2d7fbdea1afc51c7c6ad26 45c48cce2e2d7fbdea1afc51c7c6ad26 45c48cce2e2d7fbdea1afc51c7c6ad26 coords=1324,766,1300,752,1303,401,1325,397 shape=poly>
        d3d9446802a44259755d38e6d163e820 d3d9446802a44259755d38e6d163e820 d3d9446802a44259755d38e6d163e820 coords=1202,695,1217,704,1222,423,1203,423 shape=poly>
        6512bd43d9caa6e02c990b0a82652dca 6512bd43d9caa6e02c990b0a82652dca 6512bd43d9caa6e02c990b0a82652dca coords=1154,668,1146,661,1144,442,1157,442 shape=poly>
        c20ad4d76fe97759aa27a0c99bff6710 c20ad4d76fe97759aa27a0c99bff6710 c20ad4d76fe97759aa27a0c99bff6710 coords=1105,628,1116,633,1113,447,1102,447 shape=poly>
        c51ce410c124a10e0db5e4b97fc2af39 c51ce410c124a10e0db5e4b97fc2af39 c51ce410c124a10e0db5e4b97fc2af39 coords=1073,609,1081,620,1082,459,1073,463 shape=poly>


I then used ```awk``` to get print the 

	griptape@thm:~/.../Corridor$ cat corridor-tags-stripped | awk '{print $1}'
	c4ca4238a0b923820dcc509a6f75849b
	c81e728d9d4c2f636f067f89cc14862c
	eccbc87e4b5ce2fe28308fd9f2a7baf3
	a87ff679a2f3e71d9181a67b7542122c
	e4da3b7fbbce2345d7772b0674a318d5
	1679091c5a880faf6fb5e6087eb1b2dc
	8f14e45fceea167a5a36dedd4bea2543
	c9f0f895fb98ab9159f51fd0297e236d
	45c48cce2e2d7fbdea1afc51c7c6ad26
	d3d9446802a44259755d38e6d163e820
	6512bd43d9caa6e02c990b0a82652dca
	c20ad4d76fe97759aa27a0c99bff6710
	c51ce410c124a10e0db5e4b97fc2af39

## Crack the Hashes

I used crackstation to crack the hashes

	Hash								Type	Result
	c4ca4238a0b923820dcc509a6f75849b	md5		1
	c81e728d9d4c2f636f067f89cc14862c	md5		2
	eccbc87e4b5ce2fe28308fd9f2a7baf3	md5		3
	a87ff679a2f3e71d9181a67b7542122c	md5		4
	e4da3b7fbbce2345d7772b0674a318d5	md5		5
	1679091c5a880faf6fb5e6087eb1b2dc	md5		6
	8f14e45fceea167a5a36dedd4bea2543	md5		7
	c9f0f895fb98ab9159f51fd0297e236d	md5		8
	45c48cce2e2d7fbdea1afc51c7c6ad26	md5		9
	d3d9446802a44259755d38e6d163e820	md5		10
	6512bd43d9caa6e02c990b0a82652dca	md5		11
	c20ad4d76fe97759aa27a0c99bff6710	md5		12
	c51ce410c124a10e0db5e4b97fc2af39	md5		13

## Getting Out

If you open a door and examine the URL, you will see one of the hashes as the endpoint

	http://<IP_ADDRESS>/c4ca4238a0b923820dcc509a6f75849b

Let's use ```cyberchef``` to make md5 hashes for ```0``` and ```14```

	cfcd208495d565ef66e7dff9f98764da
	aab3238922bcc25a6f606eb525ffdc56

Try each hash as the endpoint.

	http://<IP_ADDRESS>/cfcd208495d565ef66e7dff9f98764da

The ```md5``` hash for ```0``` is the one that get's us out.
