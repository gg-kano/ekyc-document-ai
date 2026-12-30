# ID card checks

When someone signs up for a service online, they take a photo of their ID card. The photo may be tilted, blurred or edited. These models find the card, straighten it, check it and read what it says.

<table>
<tr><td width="120"><b>Made for</b></td><td>MyDigitalID, Malaysia's national digital ID, and clients in banking, government, insurance and telecom</td></tr>
<tr><td width="120"><b>My part</b></td><td>Mainly finding the card and reading the text. I also contributed to the photo quality and tamper checks, and led the move to Kubernetes. The whole system is a team's work</td></tr>
<tr><td width="120"><b>Now</b></td><td>In use, with 21+ document types and thousands of checks a day. The Kubernetes version is still in testing</td></tr>
<tr><td width="120"><b>Made with</b></td><td>PyTorch, YOLOv8, MobileSAM, PaddleOCR, MobileViT, OpenCV, Kubernetes</td></tr>
</table>

## The whole check

![A sample card is found, straightened, checked and read](assets/ekyc.gif)

## 1. Preparing the data

![Photos are collected, labelled and split](assets/data.gif)

Each photo gets three kinds of label: where the card is and what type it is, where each line of text is, and what the text says. The card finder learned from 15,000+ photos of 21 card types, and the text reader was trained and checked on 57,000+ cut-out lines. I also worked on the labelling tools the team used for this, and built a dashboard for comparing model versions.

## 2. Augmentation

![One photo becomes many versions](assets/augment.gif)

Phone photos come out tilted, dark or partly covered. So during training, each photo is changed a little every time: turned, moved, made darker, partly covered, or put together with three others. For the text, we also added motion blur and noise.

## 3. Finding the card

![YOLOv8 finds the card, MobileSAM traces it, and the corners are used to straighten it](assets/find.gif)

| Step | Method |
|:--|:--|
| Find the card and its type | YOLOv8, trained on our own labelled photos |
| Trace its exact shape | MobileSAM, used as it is, starting from the YOLO box |
| Get the four corners | Lines fitted to the edge of the shape, and the points where they cross |
| Straighten it | Perspective transform in OpenCV |

I worked on this with a colleague.

## 4. Reading the text

![Lines are found, cut out and read](assets/read.gif)

| Step | Method |
|:--|:--|
| Find each line of text | PP-OCRv5 mobile detection, fine-tuned on ID cards |
| Read each line | PP-OCRv5 mobile recognition, fine-tuned on cut-out lines |
| Fix the usual mix-ups | Extra training examples of O and 0, I and 1, LI and U, @ and G |

## 5. Photo quality and tamper checks

A small MobileViT model runs on the phone and checks the photo for 12 kinds of problem. Another set of models looks for signs that a card was edited. Colleagues led both, and I contributed.

## Kubernetes

![One container is split so that each model runs on its own](assets/kubernetes.gif)

All the models used to run in one container. When one was busy, everything had to be copied. I led the work to split them, so each model has its own copies, its own share of GPU memory and its own health check.

- **Scaling** follows the number of requests being worked on, because by the time replies are slow, the queue is already long.
- **Idle GPU servers** stop after one hour without traffic.
- **Each customer** has one small folder that holds only what is different for them.
- **Monitoring** is one page that someone who doesn't know Kubernetes can read.

It runs on Alibaba Cloud, with Prometheus for the numbers. It is in a test cluster, and no customer uses it yet.

## Results

**Finding the card.** On the front of Malaysian ID cards, a colleague and I cut the average corner error from 84 pixels to 4.

![Corner error from 84 to 4 pixels](assets/ekyc-corner-error.png)

| Finding the card | Before | After | Tested on |
|:--|--:|--:|:--|
| Corner error, front of the card | 84.45 px | 4.05 px | 1,344 photos |
| Corner error, back of the card | 8.84 px | 4.91 px | 347 photos |
| Overlap with the true card shape, front | 96.7% | 98.9% | 1,344 photos |
| Wrong card type | | 4 | 2,060 photos |

**Reading the text.** Fine-tuning took correct ID fields from 95% to 98.8%.

| Reading the text | Result | Tested on |
|:--|--:|:--|
| Text boxes that were right (precision) | 99.6% | 949 photos not used in training |
| Text lines that were found (recall) | 99.6% | the same 949 photos |

**Handling more people at once.** All three tests used the same three GPU servers, with 40 users at the same time and no errors.

![Checks per second with 1, 2 and 4 copies](assets/ekyc-throughput.png)

| Copies of each model | Checks per second | 95% finished within |
|--:|--:|--:|
| 1 | 3.92 | 12.7 s |
| 2 | 7.03 | 7.1 s |
| 4 | 11.16 | 4.4 s |

<sub>The animations are illustrations with a made-up card. No real ID is shown here. The code belongs to my employer.</sub>
