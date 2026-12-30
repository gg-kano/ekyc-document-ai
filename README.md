# eKYC: checking ID cards online

## What is eKYC?

eKYC stands for electronic Know Your Customer. It is how a company checks online that you are who you say you are. Instead of going to a counter, you take a photo of your ID card and of your face, and the system checks them.

This one is used by MyDigitalID, Malaysia's national digital ID, and by clients in banking, government, insurance and telecom. It handles 21+ document types and thousands of checks a day.

## What I built

The picture shows the steps in order. The blue ones are mine.

![The nine steps of a check, with the ones I built in blue](assets/overview.png)

| Part | What I did |
|:--|:--|
| **Checking the photo** | Built the model that catches a bad photo on the phone, before it is sent |
| **Finding the card** | Built the part that finds the card and makes it flat. The corner error went from 84 pixels to 4 |
| **Reading the text** | Fine-tuned the two models that find and read the text. Fields read correctly went from 95% to 98.8% |
| **Looking for edits** | Built a model that looks for changes to the photo and the text |
| **Kubernetes** | Lead the move, so each model runs and grows on its own. It is being prepared for production |

## Checking the photo

A blurred photo is caught on the phone, before it is sent, so the person can take it again straight away.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built and trained the model, and made it small enough to run on a phone.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>MobileViT, PyTorch, ONNX</td></tr>
<tr><td width="120"><b>Result</b></td><td>Which card and which side it is: <b>99.3%</b> average accuracy<br>Telling a clear photo from a bad one: <b>0.935</b> AUC (1 is perfect)</td></tr>
</table>

### How I did it

One small model answers three questions at once: is there a card and which side is it, is the photo clear, and is anything covering the text? It was trained and checked on 19,000+ labelled photos. I then made it smaller, by storing its numbers as 8-bit integers, so it can run on a phone.

<p><img src="assets/photo-quality.gif" width="720" alt="A blurred photo and one with glare are taken again, and the third one is good"></p>

## Finding the card

The card has to be found in the photo and made flat before anything on it can be read.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built this part, from training the model to finding the corners.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>YOLOv8, MobileSAM, OpenCV</td></tr>
<tr><td width="120"><b>Result</b></td><td>Corner error, front: 84.45 pixels before, <b>4.05</b> after (1,344 photos)<br>Corner error, back: 8.84 pixels before, <b>4.91</b> after (347 photos)<br>Overlap with the true card shape, front: 96.7% before, <b>98.9%</b> after<br>Wrong card type: <b>4</b> in 2,060 photos</td></tr>
</table>

![Corner error from 84 to 4 pixels](assets/ekyc-corner-error.png)

### How I did it

**1. Prepare the data.** 15,000+ photos of 21 card types, each labelled with where the card is and what type it is. The lines of text are labelled too, for reading the text.

<p><img src="assets/data.gif" width="720" alt="Photos are collected, labelled and split"></p>

**2. Augment.** Phone photos come out tilted, dark or partly covered, so the model practises on photos like that.

<p><img src="assets/augment-card.gif" width="720" alt="One photo becomes many versions"></p>

**3. Train.** YOLOv8 is trained on the labelled photos. MobileSAM is used as it is.

<p><img src="assets/train-card.gif" width="720" alt="The guess gets closer to the correct box each round"></p>

**4. Find.** YOLOv8 finds the card and its type. MobileSAM starts from that box and traces the exact shape.

<p><img src="assets/find.gif" width="720" alt="YOLOv8 finds the card and MobileSAM traces its shape"></p>

**5. Straighten.** A line is fitted to each side of the shape, and the corners are where the lines cross. A perspective transform then makes the card flat.

<p><img src="assets/straighten.gif" width="720" alt="Four corners are found, and the card is made flat"></p>

## Reading the text

The name, card number and other details on the card are turned into text.

<table>
<tr><td width="120"><b>What I did</b></td><td>Fine-tuned the two models that find the text and read it.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>PaddleOCR (PP-OCRv5 mobile), PyTorch</td></tr>
<tr><td width="120"><b>Result</b></td><td>Fields read correctly: 95% before fine-tuning, <b>98.8%</b> after<br>Finding the lines: <b>99.6%</b> precision and <b>99.6%</b> recall, on 949 photos not used in training</td></tr>
</table>

### How I did it

**1. Augment.** Small turns, changes in light and colour, motion blur and noise.

<p><img src="assets/augment-text.gif" width="720" alt="One photo becomes many versions"></p>

**2. Train.** Two models are fine-tuned on 57,000+ labelled lines and the cards they come from. One finds the lines, and one reads them.

<p><img src="assets/train-text.gif" width="720" alt="The reader gets better each round"></p>

**3. Read.** Each line is found, cut out and read. For letters it mixed up, such as O and 0 or I and 1, I added more training examples.

<p><img src="assets/read.gif" width="720" alt="Lines are found, cut out and read"></p>

## Looking for edits

Some people change the photo or the text on a real card. This check looks for that.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built a model that looks for changes to the photo and the text.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>PyTorch</td></tr>
<tr><td width="120"><b>Result</b></td><td>An edited card can be stopped, even when its text reads correctly</td></tr>
</table>

### How I did it

The model learns from genuine cards and edited cards, then looks over the photo and the text areas of a new one. I keep the details short here, so this page does not help anyone get past the check.

<p><img src="assets/tamper-check.gif" width="720" alt="A card with a changed photo is stopped"></p>

## Moving to Kubernetes

All the models used to run in one container. When one was busy, everything had to be copied. In the Kubernetes version, each one runs on its own:

![Photos come in, each model runs on its own, the copies share GPU servers, and everything is watched in one place](assets/kubernetes-overview.png)

<table>
<tr><td width="120"><b>What I did</b></td><td>Led the work to split it, so each model now runs on its own. It is being prepared for production.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Kubernetes, Docker, Prometheus, Alibaba Cloud</td></tr>
<tr><td width="120"><b>Result</b></td><td>Tested on a cluster with three GPU servers and 40 users at the same time, with no errors:<br>One copy of each model: 3.92 checks per second, 95% finished within 12.7 s<br>Two copies: 7.03 checks per second, 95% finished within 7.1 s<br>Four copies: <b>11.16</b> checks per second, 95% finished within <b>4.4 s</b></td></tr>
</table>

![Checks per second with 1, 2 and 4 copies](assets/ekyc-throughput.png)

### How I did it

Each model has its own copies, memory limit and health check. The number of copies follows the number of requests being worked on, because by the time replies are slow, the queue is already long. GPU servers stop after one hour without traffic. Each customer has one small folder with only what is different for them.

<p><img src="assets/kubernetes.gif" width="720" alt="One container is split so that each model runs on its own"></p>

<sub>I also worked on the labelling tools and built a dashboard for comparing model versions. The pictures are illustrations with a made-up card. No real ID is shown here. The code belongs to my employer.</sub>
