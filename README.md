# ID card checks

When someone signs up for a service online, they take a photo of their ID card. The photo may be tilted, blurred or edited. These models find the card, straighten it, check it and read what it says.

I work on this with a team. My main work is finding the card, reading the text, and moving the system to Kubernetes. It is used by MyDigitalID, Malaysia's national digital ID, and by clients in banking, government, insurance and telecom. It handles 21+ document types and thousands of checks a day.

**Made with** PyTorch, YOLOv8, MobileSAM, PaddleOCR, MobileViT, OpenCV and Kubernetes

![The nine steps, from preparing the data to Kubernetes](assets/overview.png)

## A. Building the models

### 1. Prepare the data

The models learn from photos that people have labelled by hand.

<p><img src="assets/data.gif" width="720" alt="Photos are collected, labelled and split"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Worked on the labelling tools the team used, and built a dashboard for comparing model versions.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td>The photos are labelled in Label Studio: the card and its type, a box around each line of text, and what the text says.<br>About 90% is used for training. The rest is kept back for checking.</td></tr>
<tr><td width="120"><b>Result</b></td><td>15,000+ training photos of 21 card types, and 57,000+ labelled lines of text</td></tr>
</table>

### 2. Augment it

Phone photos come out tilted, dark or partly covered, so the models practise on photos like that.

<p><img src="assets/augment.gif" width="720" alt="One photo becomes many versions"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Used it to train the card finder, with a colleague, and the text models.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td><b>Card finder:</b> turn up to 10°, move, scale, change the colour and light, cover a part, and put four photos together.<br><b>Text models:</b> turn up to 3°, change the colour and light, and add motion blur and noise.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Every photo looks a little different each time a model sees it</td></tr>
</table>

### 3. Train the models

Each model guesses, is corrected, and tries again.

<p><img src="assets/train.gif" width="720" alt="The guess gets closer to the correct box each round"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Trained the card finder with a colleague, and did most of the work on the text models.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td><b>Card finder:</b> YOLOv8, on 640 × 640 photos, for up to 300 rounds with AdamW.<br><b>Text models:</b> PP-OCRv5 mobile, one to find the lines and one to read them, both fine-tuned on ID cards.<br><b>Shape tracer:</b> MobileSAM, used as it is.</td></tr>
<tr><td width="120"><b>Result</b></td><td>The models used in steps 5, 6 and 8</td></tr>
</table>

## B. Checking a card

### 4. Check the photo

A blurred or cut-off photo is caught on the phone, before it is sent.

<p><img src="assets/photo-check.gif" width="720" alt="The photo is checked for sharpness, glare and whether the whole card is in view"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Contributed. Colleagues led this part.</td></tr>
<tr><td width="120"><b>How it works</b></td><td>A small MobileViT model that runs on the phone.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Checks for 12 kinds of photo problem</td></tr>
</table>

### 5. Find the card

Where is the card in the photo, and what type is it?

<p><img src="assets/find.gif" width="720" alt="YOLOv8 finds the card and MobileSAM traces its shape"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Built this with a colleague.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td>YOLOv8 finds the card and says which type it is.<br>MobileSAM starts from that box and traces the exact shape of the card.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Overlap with the true card shape, front of the card: 96.7% before, <b>98.9%</b> after (1,344 photos)<br>Wrong card type: <b>4</b> in 2,060 photos</td></tr>
</table>

### 6. Straighten it

The card is cut out and made flat, as if it had been scanned.

<p><img src="assets/straighten.gif" width="720" alt="The outline gives four corners, and the card is made flat"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Built this with a colleague.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td>Fit a line to each side of the traced shape. The corners are where the lines cross.<br>A perspective transform in OpenCV then makes the card flat.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Corner error, front: 84.45 pixels before, <b>4.05</b> after (1,344 photos)<br>Corner error, back: 8.84 pixels before, <b>4.91</b> after (347 photos)</td></tr>
</table>

![Corner error from 84 to 4 pixels](assets/ekyc-corner-error.png)

### 7. Look for edits

Has someone changed the photo or the text on the card?

<p><img src="assets/edit-check.gif" width="720" alt="The card is checked for signs of editing"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Contributed one version of a model. A colleague built the main one.</td></tr>
<tr><td width="120"><b>How it works</b></td><td>A set of models looks at the photo and the text areas of the card.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Shows if the photo or a text area looks changed</td></tr>
</table>

### 8. Read the text

The name, card number and other details are turned into text.

<p><img src="assets/read.gif" width="720" alt="Lines are found, cut out and read"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Did most of the work on this part.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td>The first PP-OCRv5 model finds each line, and the second one reads it.<br>For letters it mixed up, such as O and 0, I and 1, LI and U, or @ and G, we added more training examples.</td></tr>
<tr><td width="120"><b>Result</b></td><td>Fields read correctly: 95% before fine-tuning, <b>98.8%</b> after<br>Finding the lines: <b>99.6%</b> precision and <b>99.6%</b> recall, on 949 photos not used in training</td></tr>
</table>

## C. Running it for many people

### 9. Kubernetes

All the models used to run in one container. When one was busy, everything had to be copied.

<p><img src="assets/kubernetes.gif" width="720" alt="One container is split so that each model runs on its own"></p>

<table>
<tr><td width="120"><b>What I did</b></td><td>Led the work to split it, so each model now runs on its own.</td></tr>
<tr><td width="120"><b>How I did it</b></td><td><b>Each model</b> has its own copies, memory limit and health check.<br><b>Scaling</b> follows the number of requests being worked on, because by the time replies are slow, the queue is already long.<br><b>Idle GPU servers</b> stop after one hour without traffic.<br><b>Each customer</b> has one small folder with only what is different for them.<br><b>Monitoring</b> is one page in plain words, with Prometheus behind it.</td></tr>
<tr><td width="120"><b>Result</b></td><td>One copy of each model: 3.92 checks per second, 95% finished within 12.7 s<br>Two copies: 7.03 checks per second, within 7.1 s<br>Four copies: <b>11.16</b> checks per second, within <b>4.4 s</b><br>Same three GPU servers, 40 users at the same time, no errors<br>Still in testing on Alibaba Cloud. No customer uses it yet.</td></tr>
</table>

![Checks per second with 1, 2 and 4 copies](assets/ekyc-throughput.png)

<sub>The pictures are illustrations with a made-up card. No real ID is shown here. The code belongs to my employer.</sub>
