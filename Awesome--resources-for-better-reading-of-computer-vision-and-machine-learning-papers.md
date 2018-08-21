# Useful tools for your Computer Vision PhD

## Disclaimers

<details>

<summary> Is your research similar to mine ? Could this be useful to you ? </summary>

<p>
<ul>
<li> I am a PhD student in Computer Vision, and most of my research involves coding and running experiments (little equations, a lot of visualizations, much more time spent in the terminal then with a pen and a paper)</li>
<li> My remarks are therefore mostly focused on optimizing experiment-centric research (in contrast to, for instance, theoretical research, for which I have no previous experience !) </li>
</ul>
</p>

</details>

## Motivation

<details> <summary> Why I think this could be useful for someone </summary>

- Best practices for research can be found out organically as you start, through (sometimes painful) trial and error cycles, but there must be a better way !
- A PhD can be a race against time (you have to stay up-to-date with recent publications, you have to match state of the art results which is getting more and more competitive as time goes, and you have to finish writing your thesis before your funding runs out!)
- Other people have gone through the trial-and-error process before you, and maybe instead of repeating the process you can learn from them
- After going through several "How did I not find out about this earlier?!" moments, I think it would be great to gather in writing some tools and best-practices that I wish I had found out about earlier !

</details>

## Reading resources : Keeping up with our quickly evolving field

Computer vision has attracted significant interest since deep-learning has made its latest breakthrough in 2012, this means the field gets more and more crowded, and keeping up with latest papers can become a challenge.

Thankfully there are some tools that can help you with that !


<details> <summary> <a href="http://www.arxiv-sanity.com"><b>arxiv sanity</b></a>: A nice wrapper over <a href="https://arxiv.org/">arxiv</a> to search for recent machine learning and vision papers </summary> 

#### Pros: 

- easy query of papers with the research tool using keywords, author names, ...
- allows you to save papers in a virtual library for future reading
- good [top recent](http://www.arxiv-sanity.com/top?timefilter=month&vfilter=all) functionality based on what people put into their library (which I found a more reliable metric then [hype](http://www.arxiv-sanity.com/toptwtr?timefilter=month) which is based on tweets

#### Cons:
- only covers the last three years, so only useful to find recent papers

</details>

<details><summary><a href="https://www.arxiv-vanity.com/"><b>arxiv vanity</b></a>: A tool to read arxiv papers in your browser, useful to read papers on your smartphone ! </summary>

#### Pros:
- Simple interface which converts arxiv papers to webpages for easy scrolling

#### Cons:
- No easy tools to annotate the paper on your smartphone

</details>

<details><summary><a href="https://github.com/jnv/lists"><b>awesome paper lists on github </b> </a>: Lists of "awesome" papers and resources specific to a subject</summary>

#### Pros:
- Exist on a large variety of topics, and at different granularitiees, don't know where to start ? Try a [search on github](https://github.com/search?q=awesome+lists) with `awesome list` and some additional keywords
- For instance, for me the most interesting ones are [awesome-hand-pose-estimation](https://github.com/xinghaochen/awesome-hand-pose-estimation) [awesomep-deep-vision](https://github.com/kjw0612/awesome-deep-vision)
- Can allow to keep-up with papers of a very specific subfield (as in the [hand-pose-estimation case]((https://github.com/xinghaochen/awesome-hand-pose-estimation))
 
#### Cons:

- Relies purely on community efforts 
- Might not exist for your specific sub-domain of interest (for instance, I surprisingly wasn't able to find a body-pose awesome list), this is the opportunity to create one ! It will surely benefit the community
</details>

<details>
<summary><a href="https://github.com/aleju/papers"><b>Aleju's papers</b></a>: Alexander Jung's paper summaries of a large number of popular deep learning papers, understand many popular deep learning papers in a fraction of the full paper's reading time </summary>

#### Pros:

- Covers a **lot** of papers, probably any fundation paper of deep learning ([batch-norm](https://github.com/aleju/papers/blob/00738fd38435e224aa10c04421e6abea199b92a6/neural-nets/Batch_Normalization.md), [adam](https://github.com/aleju/papers/blob/00738fd38435e224aa10c04421e6abea199b92a6/neural-nets/Adam.md), ...), a lot of widely-used papers ([Mask-RCNN](https://github.com/aleju/papers/blob/3d0fe44ad55e143390bd298dfd1d5c6050a5bcca/neural-nets/Mask_R-CNN.md), [Cycle-GAN](https://github.com/aleju/papers/blob/6873ee03a24b2ab08fae20eeeb323ae06511b969/neural-nets/Unsupervised_Image-to-Image_Translation_Networks.md), ...)
- If you want to understand some hype or widely used paper, chances you will find it there, and if you find it it will help you understand the general ideas as well as the implementation details

#### Cons:
- Of course, not *all* papers are available in this cheat-sheet format

</details>

## If you ended up here you might be interested in...

[Bill Freeman's 2014 slides on writing a good CVPR submission](https://billf.mit.edu/sites/default/files/documents)/cvprPapers.pdf)