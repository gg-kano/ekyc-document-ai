# ID card checks

When someone signs up for a service online, they take a photo of their ID card. The photo may be tilted, blurred or edited. These models find the card, straighten it, check it and read what it says.

<table>
<tr><td width="120"><b>Made for</b></td><td>MyDigitalID, Malaysia's national digital ID, and clients in banking, government, insurance and telecom</td></tr>
<tr><td width="120"><b>My part</b></td><td>Mainly finding the card and reading the text. I also contributed to the photo quality and tamper checks, and led the move to Kubernetes. The whole system is a team's work</td></tr>
<tr><td width="120"><b>Now</b></td><td>In use, with 21+ document types and thousands of checks a day</td></tr>
<tr><td width="120"><b>Made with</b></td><td>PyTorch, YOLOv8, MobileSAM, PaddleOCR, Kubernetes</td></tr>
</table>

## How it works

![A sample card is found, straightened, checked and read](assets/ekyc.gif)

## Results

**Finding the card.** On the front of Malaysian ID cards, a colleague and I cut the average corner error from 84 pixels to 4.

![Corner error from 84 to 4 pixels](assets/ekyc-corner-error.png)

**Reading the text.** I fine-tuned the text reader, which took correct ID fields from 95% to 98.8%.

**Handling more people at once.** I led the move to Kubernetes, where each model runs on its own. All three tests below used the same three GPU servers. This version is still in testing.

![Checks per second with 1, 2 and 4 copies](assets/ekyc-throughput.png)

<sub>The animation is an illustration with a made-up card. No real ID is shown here. The code belongs to my employer.</sub>
