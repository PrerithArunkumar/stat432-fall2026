---
id: w12-prerith2-spectral-eigenvectors-skip-and-count
title: "Why do we skip the first eigenvector, and how many should we keep?"
author: prerith2
---

I’m a bit confused about one step in spectral clustering. After we build the similarity graph and compute the Laplacian L = D − W, we take the eigenvectors with the smallest eigenvalues as each point’s new coordinates. But we always throw out the very first one.

I understand that the smallest eigenvalue is always 0 and its eigenvector is constant (all ones), so every point gets the same value and it can’t separate anything. What I don’t get is what happens when the graph has disconnected pieces. Then there are several zero eigenvalues, and their eigenvectors are supposedly the cluster indicators. In that case, should we still skip the first one, or is it actually useful?

The related question is how many eigenvectors to keep. The usual answer is “keep k for k clusters,” but in practice we don’t know k ahead of time. I’ve seen the eigengap heuristic: sort the eigenvalues and look for a big jump between λₖ and λₖ₊₁. But on real, noisy data the eigenvalues often rise smoothly with no obvious gap.

How do people actually choose the number of spectral coordinates when the eigenvalues don’t show a clear gap?
