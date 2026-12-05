---
layout: paper
title: "A Spectral Perspective on Catastrophic Forgetting"
venue: Under review at TMLR
permalink: /papers/spectral-forgetting/
img: assets/img/papers/spectral-forgetting/card.png # card image on the projects page
importance: 2
category: work
description: >-
  Changes involving the spectral edge of each weight matrix contribute disproportionately to both the learning of new
  tasks and the forgetting of earlier ones, and later learning lands in the same edge.

authors:
  - { name: Mahdi Kallel, url: /, me: true, affil: [1] }
  - { name: Nour Jamoussi, affil: [2] }
  - { name: Johannes Tölle, affil: [3] }
  - { name: Marios Kountouris, affil: [4] }
  - { name: Carlo D'Eramo, affil: [1] }
affiliations:
  - University of Würzburg
  - EURECOM
  - University of Luxembourg
  - DaSCI, University of Granada

links:
  - { label: Paper, icon: ai ai-arxiv, url: "https://arxiv.org/abs/2611.38717" }

hook: >-
  Methods for reducing forgetting rely on gradients, curvature or activations computed from past data. Training,
  however, shapes the weights. Where in a network's weight matrices is earlier learning stored, and why does later
  training disrupt it?

hero:
  src: papers/spectral-forgetting/walkthrough.mp4
  poster: papers/spectral-forgetting/walkthrough-poster.png
  caption: >-
    The paper in four minutes, narrated, on one measured ResNet-18 layer.

tldr: >-
  We call the directions of a weight matrix whose singular values lie outside the Marchenko–Pastur range its
  **spectral edge**. Changes involving the edge **contribute disproportionately to both the learning of new tasks and
  the forgetting of earlier ones**. Protecting it reduces forgetting more than protecting an equal number of bulk
  directions.

method:
  title: Setup
  intro: >-
    Spectral methods for updating pretrained models treat the directions with the largest singular values as the
    primary carriers of previously acquired knowledge, but fix the protected directions by a chosen rank or energy
    threshold. We leverage random matrix theory to set this threshold in a principled manner, taking the spectrum of a
    random matrix as a reference for which directions carry learned structure, and follow these directions as a network
    learns one task after another.
  steps:
    - title: Train tasks in sequence
      text: >-
        Starting from random or pretrained weights, a network learns four tasks T1–T4 in sequence, without access to
        the data of earlier tasks. The learning gain of task $$j$$, the decrease of its loss $$L_j$$ during its own
        stage, is the scale for comparing loss changes across tasks. The forgetting $$F_{ij}$$ of task $$j$$ after
        stage $$i$$ is the rise of its loss since it was learned.
      eq: >-
        \text{gain}_j = L_j(\mathbf{W}_{j-1}) - L_j(\mathbf{W}_j), \qquad F_{ij} = L_j(\mathbf{W}_i) - L_j(\mathbf{W}_j) \quad (i > j)
      image: papers/spectral-forgetting/01_forgetting.svg
      caption: >-
        The loss on earlier tasks rises as later tasks are learned, for (a) the MLP on four MimicGen tasks (T1: square,
        T2: threading, T3: coffee, T4: three-piece assembly), (b) ResNet-18 on four disjoint 25-class splits of
        CIFAR-100 and (c) GPT-2 on four text domains (T1: English, T2: mathematics, T3: code, T4: German). Each curve
        shows the validation loss on one task from the start of its own training onward.
    - title: Decompose into modes
      text: >-
        Each hidden weight matrix maps an input $$h$$ to $$Wh$$. In its singular value decomposition, the right
        singular vector $$v_k$$ selects an input direction, the left singular vector $$u_k$$ gives the corresponding
        output direction, and the singular value $$\sigma_k$$ sets the strength of the map between them. We call each
        triple $$(\sigma_k, u_k, v_k)$$ a mode.
      eq: W = U\Sigma V^\top = \sum_k \sigma_k u_k v_k^\top
      image: papers/spectral-forgetting/setup_modes.png
      caption: >-
        The weight matrix of one ResNet-18 layer as output directions, strengths and input directions.
    - title: Find the spectral edge
      text: >-
        At random initialization, the singular values lie within a band predicted by the Marchenko–Pastur (MP) law,
        the bulk, and some leave it as the network learns. Following Staats et al. (2025), we fit the MP bulk to each
        hidden weight matrix at each checkpoint. Modes above its upper cutoff $$\sigma_+$$ form the upper edge, those
        below its lower cutoff $$\sigma_-$$ the lower edge, and together they form the spectral edge.
      eq: >-
        \text{edge} = \{\, k : \sigma_k > \sigma_+ \ \text{or}\ \sigma_k < \sigma_- \,\}
      image: papers/spectral-forgetting/02_spectrum.svg
      caption: >-
        Singular values of the first convolution of ResNet-18's residual block 5 before (top) and after (bottom) the
        first task, with the fitted MP density (dashed). Most singular values reside in the bulk, while some break out
        of either end and form the edge.
    - title: Split a displacement
      text: >-
        The displacement of stage $$i$$ is its net weight change $$\Delta W_i = W_i - W_{i-1}$$. With $$P_U$$ and
        $$P_V$$ the projectors onto the output and input directions of a chosen set of modes, $$(I-P_U)\Delta W(I-P_V)$$
        retains only the components whose input and output directions both lie outside them, and the rest is the part
        involving the chosen modes. Choosing the edge modes gives the edge-involving part. Choosing as many random
        bulk modes gives the rank-matched bulk-involving part, the control.
      eq: \Delta W - (I-P_U)\,\Delta W\,(I-P_V)
      image: papers/spectral-forgetting/setup_split.png
      caption: >-
        One ResNet-18 layer at the end of T4, with its spectrum at the end of T3 outlined. Hatching marks the modes
        each removal selects: the edge (top) or as many random bulk modes (bottom).
    - title: Read the gradient
      text: >-
        For a layer with pre-activation $$Wh$$, let $$\delta$$ be the gradient of the loss with respect to $$Wh$$. Each
        application of the layer contributes the outer product $$\delta h^\top$$ to the weight gradient. Its
        coefficient from input direction $$v_l$$ to output direction $$u_k$$ factorizes, so its magnitude depends on
        the strength of the input projection onto $$v_l$$ and the error projection onto $$u_k$$.
      eq: u_k^\top (\delta h^\top)\, v_l = (u_k^\top \delta)(v_l^\top h)
      image: papers/spectral-forgetting/setup_gradient.png
      caption: >-
        One example of T2 in the ResNet-18 layer at the end of T1: its input $$h$$ read by $$V^\top$$, the singular
        values $$\Sigma$$, and its error $$\delta$$ read by $$U^\top$$, with upper-edge directions in red.
    - title: Protect the edge
      text: >-
        Before learning a new task, we add the upper- and lower-edge directions of its starting checkpoint to those
        protected for earlier tasks, and remove the part of each proposed update involving them. We project both the
        gradient and the optimizer's update, so momentum, adaptive rescaling and weight decay cannot reintroduce
        protected directions. As a control, bulk protection protects as many randomly chosen bulk modes.
      eq: \Delta W \leftarrow (I-P_U)\,\Delta W\,(I-P_V)
      image: papers/spectral-forgetting/setup_protect.png
      caption: >-
        The ResNet-18 layer at the start of T2 in T1's singular basis, with output directions as rows and input
        directions as columns. Edge protection holds the rows and columns of T1's edge (red), bulk protection those of
        as many random bulk modes (blue).

questions:
  title: Results
  intro: >-
    We trace sequential training from scratch and without replay in three settings: an MLP imitates a sequence of robot
    manipulation skills from MimicGen, ResNet-18 learns disjoint classes of CIFAR-100, and GPT-2 is trained on English,
    mathematical, code and German text. A pretrained GPT-2 fine-tuned on four text classification tasks extends the
    study to pretrained networks. Numbers average five seeds.
  items:
    - title: Where is a task learned?
      thumb: papers/spectral-forgetting/02_fossil.svg
      figures:
        - src: papers/spectral-forgetting/02_fossil.svg
          wide: true
          caption: >-
            Removing the edge-involving part of a stage's displacement (upper-left triangles) or the bulk-involving
            part of as many random bulk modes (lower-right), for (a) the MLP, (b) ResNet-18 and (c) GPT-2. Rows are
            training stages and columns evaluated tasks, so the diagonal holds the task learned in that stage. Values
            are the change in validation loss in units of the task's learning gain, positive for damage and negative
            for recovery.
      findings:
        - >-
          Removing the edge-involving part impairs the task learned during that stage more than the rank-matched bulk
          removal at every stage of every network, by a factor of ten or more on the first task.
        - >-
          Removing the edge-involving part of a later task's displacement lowers the loss on earlier tasks in 16 of 18
          comparisons, while the rank-matched bulk removal restores far less.
        - >-
          At equal energy, edge removal still damages the newly learned task more in 11 of 12 stages, so the size of
          the change does not explain these effects.

    - title: Does the edge persist across tasks?
      thumb: papers/spectral-forgetting/03_stratigraphy.svg
      figures:
        - src: papers/spectral-forgetting/03_stratigraphy.svg
          wide: true
          caption: >-
            Persistence across the stages that learn T2, T3 and T4, for (a) the MLP, (b) ResNet-18 and (c) GPT-2. Each
            bar splits the modes after the stage into lower edge, MP bulk and upper edge, with widths giving each
            region's share. The number in each region is its persistence, the mean squared projection of its singular
            vectors onto the same region after the stage. The thin bar under each region runs to that persistence, grey
            up to its chance level.
      findings:
        - >-
          In the example layers, the upper edge holds only a small fraction of each matrix's modes, with a chance level
          of at most 0.20, yet most of it persists from one stage to the next, at 0.77 to 0.89. The bulk persists more
          in absolute terms, but much closer to the level predicted by its size.
        - >-
          The lower edge persists less, at 0.31 to 0.48 in ResNet-18 and GPT-2 against chance levels below 0.015, yet
          still far above chance.
        - >-
          Across the three settings, both edges persist well above their chance levels in the pooled results. The
          upper-edge subspaces remain largely aligned across successive tasks, even as the loss on earlier tasks
          increases.

    - title: Do individual edge modes persist?
      thumb: papers/spectral-forgetting/04_spectral_evolution.svg
      figures:
        - src: papers/spectral-forgetting/04_esd_layers.png
          wide: true
          caption: >-
            After the last task, from top to bottom in the MLP's layer 1, ResNet-18's block 5 conv1 and GPT-2's block 12
            up-projection: (a) the spectrum with the fitted MP law and edge modes colored by the task in which they
            entered the edge, (b) a zoom into its upper edge and (c) the layer's edge modes after each task, split into
            modes that entered in that stage (hatched), modes kept from earlier stages and modes that left for the bulk
            (below zero). Modes are matched across consecutive checkpoints by the one-to-one assignment that maximizes
            the total overlap between their rank-one maps.
      findings:
        - >-
          Each mode and its matched partner keep nearly the same singular value relative to the upper MP cutoff,
          suggesting that the matching successfully follows a mode across stages.
        - >-
          More modes typically enter the edge than leave it at each stage. In the ResNet-18 layer, all 24 modes that
          enter the edge with T1 are still in it after T4.
        - >-
          Counting every hidden matrix over five seeds, the edge still holds 97% of its T1 modes after T4 in ResNet-18
          and in the MLP, and 81% in GPT-2, and it grows with every task. Later tasks thus start from a larger edge
          built over several earlier tasks.

    - title: Where does later learning land?
      thumb: papers/spectral-forgetting/05_traffic_examples.svg
      figures:
        - src: papers/spectral-forgetting/05_traffic_examples.svg
          wide: true
          caption: >-
            Displacement during T2 in the singular basis of the starting checkpoint, for (a) the MLP's expanding hidden
            matrix, (b) the first convolution of ResNet-18's residual block 5 and (c) the feed-forward up-projection of
            GPT-2's last block. Blocks pair output directions (rows) with input directions (columns) among the upper
            edge, bulk, lower edge and null directions. Color is the mean squared displacement per entry relative to
            the matrix mean, and numbers give each block's share of the displacement energy in percent.
      findings:
        - >-
          The upper edge receives far more displacement energy than its share of matrix entries. In the ResNet-18
          layer, blocks involving upper-edge directions contain 11% of the entries and receive 39% of the displacement
          energy.
        - >-
          Displacement per entry is strongest within the upper edge at every task boundary in all three settings, at
          least twice any other block.
        - >-
          The upper-edge subspaces remain largely aligned across a stage, so the displacement within the edge modifies
          the mapping between the inherited input and output edge directions. Later learning can therefore alter the
          mapping on which earlier tasks depend, even when the underlying subspaces largely persist.

    - title: Why does it land in the inherited edge?
      thumb: papers/spectral-forgetting/07_ports_next.png
      figures:
        - src: papers/spectral-forgetting/07_ports_current.png
          wide: true
          caption: >-
            At the end of T1, for (a) the MLP, (b) ResNet-18 and (c) GPT-2: the spectrum with the fitted MP bulk (top)
            and each mode's error projection $$\mathbb{E}[(u_k^\top\delta)^2]$$ ($$U$$) and input projection
            $$\mathbb{E}[(v_k^\top h)^2]$$ ($$V$$) on the data of the task just learned (bottom). Each projection is
            divided by its mean over the layer's bulk modes on the same task data, so values above one, the horizontal
            line, mark a stronger projection than onto an average bulk direction. Dotted lines mark the MP boundaries.
        - src: papers/spectral-forgetting/07_ports_next.png
          wide: true
          caption: >-
            The same layers at the same checkpoint, with the projections on the data of the next task, before any
            training on it.
        - src: papers/spectral-forgetting/08_gradient_layers.png
          wide: true
          caption: >-
            Squared entries of the incoming gradient $$U^\top\widehat G V$$ for T2 at the end of T1, for (a) the MLP,
            (b) ResNet-18 and (c) GPT-2, relative to their mean over the full matrix, with the upper edge dashed. Each
            window shows the upper-edge modes and as many adjacent bulk modes. The entries are largest where upper-edge
            inputs meet upper-edge errors.
      findings:
        - >-
          On the task just learned, inputs and errors both project strongly onto the upper edge. Learning built the edge
          from these same factors, since each gradient of that task took its input side from the task's inputs and its
          output side from its errors.
        - >-
          On the data of T2, on which the network has not yet been trained, the inputs of the three example layers
          project onto the upper edge 6.3 to 7.3 times more strongly than onto the bulk, much as they do on T1's data,
          while the errors favor it less. In every network, the inputs and the errors of the upcoming task each favor the upper edge in at least 90% of
          hidden matrices, counted at every task boundary and in every seed.
        - >-
          Before any update, blocks involving upper-edge directions receive 2.2 to 8.9 times the mean gradient energy
          per entry in every inspected layer and at every task boundary. The gradient thus points at the upper edge
          from the first step.

    - title: Does protecting the edge reduce forgetting?
      thumb: papers/spectral-forgetting/08_edge_freeze.svg
      figures:
        - src: papers/spectral-forgetting/08_edge_freeze.svg
          wide: true
          caption: >-
            Validation loss under edge protection (upper-left triangles) and bulk protection (lower-right) compared
            with ordinary training, for (a) the MLP, (b) ResNet-18 and (c) GPT-2. Rows are completed stages and columns
            evaluated tasks. Values are in units of the task's learning gain under ordinary training, so negative values
            mean a lower loss than ordinary training.
        - src: papers/spectral-forgetting/09_gpt2_finetune.svg
          caption: >-
            WebText held-out loss rise of pretrained GPT-2 during fine-tuning on four text classification tasks,
            without protection or with bulk, upper-edge or full-edge protection. Edge protection reduces the final rise
            by about a fifth, while bulk protection increases it by about a tenth.
      findings:
        - >-
          In ResNet-18, edge protection nearly halves final forgetting on T1–T3, from 54% of the ordinary learning gain
          to 28%, compared with 51% under bulk protection. On T2–T4, it finishes higher than ordinary training by just
          0.5% of the ordinary learning gain.
        - >-
          In the MLP and GPT-2, it lowers forgetting by about a third and a tenth, at a cost below 1% of the learning
          gain. Bulk protection yields about as much forgetting as ordinary training in the MLP and ResNet-18.
        - >-
          In pretrained GPT-2, protecting the edge cuts the WebText loss rise after four classification tasks from 0.31
          to 0.24 nats per token. Bulk protection increases the loss rise after every task in every seed.

remarks:
  title: Takeaways
  items:
    - >-
      Changes involving the spectral edge, a minority of the networks' modes, contribute disproportionately to both the
      learning of new tasks and the forgetting of earlier ones.
    - >-
      The upper edge largely persists across tasks, retaining many previously formed modes as new ones emerge.
    - >-
      A new task's inputs and errors project strongly onto this edge even before training begins, consistent with the
      concentration of later weight changes that alter the inherited mapping while largely preserving its subspaces.
    - >-
      Protecting the edge, which relies solely on the weights, reduces forgetting more than protecting an equal number
      of bulk directions, at a small cost to new learning, and slows the erosion of pretraining.
    - >-
      Updates through the remaining directions can still alter the representations on which earlier tasks depend, and
      as the protected spans grow across tasks, fewer directions remain for new updates.

bibtex: |
  @article{kallel2026forgetting,
    author        = {Mahdi Kallel and Nour Jamoussi and Johannes T{\"o}lle and Marios Kountouris and Carlo D'Eramo},
    title         = {A Spectral Perspective on Catastrophic Forgetting},
    journal       = {Under review at Transactions on Machine Learning Research},
    year          = {2026},
    url           = {https://arxiv.org/abs/2611.38717},
    eprint        = {2611.38717},
    archivePrefix = {arXiv},
  }
---
