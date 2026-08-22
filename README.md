# QR-code-using-pyton
text = input("enter your URL name ")
filename = input("enter your file name")
qr = qr.qrcode .make(text)
qr.save (filename + " .png")
print("QR code saved successfully@")
