# CIFAR‑10 data sheet

## Dataset identification

Your name — Sharise Griggs

Date — September 17, 2026

Dataset name — CIFAR-10

Publisher — University of Toronto, Department of Computer Science (official CIFAR dataset page)

Web address — https://www.cs.toronto.edu/~kriz/cifar.html

Version or date accessed — Accessed September 17, 2026

## Motivation

CIFAR-10 was made to give researchers a set of pictures with labels they could trust. It came from a much bigger dataset called 80 Million Tiny Images. The bigger dataset had some labels that were not always correct because the pictures came from internet searches.

Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton created CIFAR-10. It was made for research where a computer learns how to tell what is in a picture. The project was funded by the Canadian Institute for Advanced Research, also called CIFAR.

One reason this dataset was needed was because researchers needed a smaller set of pictures with labels that had been checked. This made it easier to train and test image classification programs.

## Composition

One item in this dataset is one small color picture with a label that tells what kind of object is in the picture. Each picture is 32 by 32 pixels.

There are 60,000 pictures total. There are 50,000 pictures for training and 10,000 for testing. The pictures are divided into 10 groups: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. Each group has 6,000 pictures.

In the Python version, each picture has pixel information for red, green, and blue. It also has a number from 0 to 9 for the label. Another file explains which number goes with each class name.

This is not a dataset about people, and there is no person category. I could not find information that says whether people may appear in the background of some pictures.

I also could not find information saying that the released dataset has missing pixels or missing labels. The dataset is not a random picture of the real world because the creators purposely chose 6,000 pictures for each class and rejected pictures that did not meet their rules.

## Collection

The pictures in CIFAR-10 came from the 80 Million Tiny Images dataset. That larger dataset was made by searching the internet for different words from WordNet. The researchers used search sites such as Google, Flickr, and AltaVista to find pictures.

For CIFAR-10, students looked at the pictures and decided if each picture really belonged in the class it was supposed to be in. The students were paid by the hour. The creators also checked the labels themselves.

I could not find information on the official CIFAR website or in the 2009 report that explains whether people who made or appeared in the original internet pictures gave permission for the pictures to be used.

Some pictures were left out on purpose. Pictures could be rejected if they did not match the class, were drawings instead of real-looking photos, did not clearly show the object, or were duplicates. The larger Tiny Images dataset also removed exact duplicates and some pictures with very large white areas.

## Processing

Before CIFAR-10 was released, the pictures had already been made very small at 32 by 32 pixels. The creators then had people check the pictures and labels. Pictures that did not follow the rules were removed. They also checked for duplicate pictures and removed them.

The final pictures were separated into training and testing groups. There are 50,000 training pictures and 10,000 testing pictures.

The original 80 Million Tiny Images dataset was much larger, so CIFAR-10 is only a selected part of it. Some choices cannot be undone just by using CIFAR-10. For example, the pictures were resized, some pictures were rejected, duplicates were removed, and only 10 classes were chosen.

## Uses

CIFAR-10 has been used to study how computers can learn to recognize and classify pictures. It is useful for school projects, research, and comparing different image classification methods.

One thing this dataset should NOT be used for is a serious safety system by itself, such as a self-driving car, medical diagnosis, or identifying military targets. The pictures are very small and there are only 10 classes, so the dataset does not have enough information for those kinds of jobs.

It also should NOT be used to identify people or make decisions about people. It was not made for that purpose and it does not have information about people's age, race, gender, or other personal groups.

The dataset also would not do a good job representing objects that are not included in its 10 classes. The number of pictures in each class is balanced on purpose, so it does not show how often these objects actually appear in the real world.

## Distribution and maintenance

The University of Toronto website lets people download CIFAR-10 in different formats, including Python, MATLAB, and binary files. The website also tells users to cite Alex Krizhevsky's 2009 report when using the dataset.

I could not find a specific license for CIFAR-10 on the official website or in the report, so I am not going to guess what the license is.

The dataset was created by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton. The official CIFAR-10 page is hosted by the University of Toronto Department of Computer Science.

I also could not find information saying how often CIFAR-10 is updated, who currently maintains it, or exactly what happens if someone finds an error in the dataset.

## What I could not determine

• Permission or consent: I could not find out whether people who made or appeared in the original internet pictures gave permission for the pictures to be used. I checked the official CIFAR-10 website and the 2009 report.

• People in the pictures: I could not find out whether some pictures have people in the background. The official information only explains the 10 object classes.

• License: I could not find a specific license for CIFAR-10 on the official website or in the 2009 report.

• Updates and maintenance: I could not find information saying how often CIFAR-10 is updated or who currently maintains it. I checked the official website and the report.

• Errors: I could not find instructions explaining what happens if someone finds a wrong label or another error in the dataset.

If someone is using CIFAR-10 for the first time, they should know that it is mainly for practicing and testing image classification. The pictures are very small and only belong to 10 classes. The training pictures and testing pictures should stay separate so the testing pictures can be used to see how well the program learned. A good result on CIFAR-10 does not mean the same program will work on every type of picture in the real world. If someone changes, removes, or relabels any pictures, they should write down what they changed so the next person knows what happened.

1. University of Toronto, “CIFAR-10 and CIFAR-100 datasets,” official dataset page: https://www.cs.toronto.edu/~kriz/cifar.html
2. Alex Krizhevsky, “Learning Multiple Layers of Features from Tiny Images” (2009), especially Sections 1.2.1 and 3.1: https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf
Accessed September 17, 2026.
