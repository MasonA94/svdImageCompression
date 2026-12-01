# How Much of a Photo Can You Throw Away?

![Original photo and three compressed versions](figures/hero.png)

**A 512 x 512 photo can be stored 13 times smaller with only 10% error, but tilting a striped image by just 5 degrees makes it 69 times harder to compress.**

## The question
We wanted to find out how many numbers you really need to store a photo, and which kinds of pictures can be shrunk a lot without looking much different. Image compression matters because photos are everywhere and storage and bandwidth are limited.

## The idea
A grayscale image is a matrix of brightness values. The singular value decomposition (SVD) writes any matrix as a sum of simple rank-one pieces, ordered from most to least important:

$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$

Keeping only the first k pieces needs k(m + n + 1) numbers instead of mn. The Eckart-Young theorem says no other choice of k pieces gives a smaller error.

## Results
1. **Storage vs. quality.** On the 512 x 512 camera photo, 10% error needs only k = 21 (12x fewer numbers), 5% error needs k = 73 (3.5x), and 1% error needs k = 263, which stores more numbers than the original photo. Our own night-time stadium photo is much harder, because of its crowd and fine detail: 10% error needs k = 132, only a 2.6x saving.

   ![Error vs. compression](figures/error_vs_ratio.png)

2. **Which images the SVD likes.** Tilting a striped image by 5 degrees raised the k needed for 5% error from 1 to 69, because the SVD only finds patterns that line up with rows and columns. A checkerboard has rank 2 and compresses 64x, while random noise needs k = 198 and ends up 0.65x, i.e. bigger than the original.

   ![Same stripes, different angles](figures/angles.png)

## Limitations
- Our error measure does not always match what people see: the text image has only 13.6% error at k = 5 but is unreadable, because most of its pixels are plain background.
- Our "compression ratios" count stored numbers, not bytes. A pixel takes 1 byte but an SVD number takes 8 (float64), so in bytes the camera photo stops saving space after about k = 31, and real formats such as JPEG compress much better.

## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then Runtime -> Run all. Our functions are in `src/compress.py`.

## Data and references
- Test images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: taken by Mason Allison.
- C. Eckart and G. Young (1936), The approximation of one matrix by another of lower rank, Psychometrika 1, 211-218.

## Use of AI tools
[Teammates: Mason Allison] Claude was used only to double check all the requirements of milestone 5 were fulfilled by Mason Allison.

## About
Mason Allison, Jordan Contave, Matt Carey, JJ Dia, Mason Adams, MATH 344L, University of South Carolina, Fall 2026.
