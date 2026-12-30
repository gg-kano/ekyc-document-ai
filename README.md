# ID card checks

Models that find an ID card in a phone photo, check it and read it. Used by MyDigitalID, Malaysia's national digital ID, and by clients in banking, government, insurance and telecom.

![A sample card is found, straightened, checked and read](assets/ekyc.gif)

<br>

![Corner error from 84 to 4 pixels](assets/ekyc-corner-error.png)
*Finding the four corners of a Malaysian ID card. I did this with a colleague.*

<br>

![Checks per second with 1, 2 and 4 copies](assets/ekyc-throughput.png)
*Each model now runs on its own in Kubernetes. All three tests used the same three GPU servers. This version is still in testing.*

<br>

I also fine-tuned the text reader, which took correct ID fields from 95% to 98.8%.

The whole system is a team's work. It covers 21+ document types and thousands of checks a day. My main parts were finding the card and reading the text, and I contributed to the photo quality and tamper checks.

Made with PyTorch, YOLOv8, MobileSAM, PaddleOCR and Kubernetes.

<sub>The animation is an illustration with a made-up card. No real ID is shown here. The code belongs to my employer.</sub>
