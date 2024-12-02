# Chapter 12

Wednesday, September 25, 2024

2:12 PM

## Design Overview

Employers and everyone wants to know what works best together and is compatible.

When people learning things they go through Bloom's Taxonomy which is Creating, Evaluating, Analyzing, Applying, Understanding, and Remembering,

## Computer System Design

There are different types of computer systems for different needs for someone who does CAD/CAM and Graphics Design they need the following in their workstations.

- **Powerful Multi-core processor(s)**
- **Maximum System RAM**
- **High-end Video Card(s) with maximum video RAM and Graphics**
- **Large Displays or Dual Displays**
- **Large Capacity Hard Drives and SSDs**
- **Peripherals such as Digital tablets, scanners, plotters, and 3D printers**
- **Quality Input Devices**

**Gaming Computers**

- Powerful Multi-core processor(s)
- Maximum System RAM
- High-end Video Card(s) with maximum video RAM and Graphics
- Large Displays or Dual Displays
- Large Capacity Hard Drives and SSDs
- High-end Cooling
- High-definition Sound card and speakers

**Audio/video editing workstations:** These are computers that are used to manipulate sounds (shorten, add, overlay, and so on) and/or video. They require a lot of on-site storage for storing the media and RAM for manipulation in the software. They reuire the follow.

- **Specialized Video Cards with Maximum RAM and GPU**
- **Specialized Sound Cards and Speakers**
- **Very fast and large capacity hard drives**
- **Dual Monitors**
- **Powerful Multi-core processors**
- **Large amounts of system RAM**
- **Quality Input Devices**
- **A tablet, scanner, or mixer**

**Virtualization Workstations:** These are workstations that have at least one operating system operating in a virtualized environment or uses hardware and software virtualization techniques to provide an end user with a controlled workstation environment (thin-client).

- **Maximum CPU Cores**
- **Maximum RAM**
- **Multiple, fast, large-capacity hard drives**
- **SSDs**
- **Network-attached storage for additional storage that can be shared with other devices**

**Thin Clients:** This type of workstation is a desktop or laptop that has a display, mouse, keyboard, and network connectivity to run applications from a server similar to a terminal. They are less expensive but the server has more requirements and requires a storage area network. In order for them to work they must meet the minimum requirements for the operating system they are going to run.

- **Meets Minimum Requirements for the operating system**
- **1Gb/s preferred network connectivity over a wire**
- **Basic Applications**
- **Optional Display privacy screen**

**Thick Client Workstations:** These are considered general purpose computers where everything is stored on a local drive within the client. These can be All-in-one computers and pre-built desktops,

- **The meet the recommended hardware requirements for the operating system**
- **Meet hardware and software requirements for software and applications**
- **Optional privacy screen**
- **Optional Dual Displays**

**Home Theater PCs (Niveus Rainier and Niveus Edge):** These are computers that are located near and are part of a home theater setup running software such as Plex and output video suited more for a TV than a computer display. They typically have remote controls.

- **Compact form factor case (except for Rainier) with quiet case and power supply fans**
- **Surround-Sound Audio Ports**
- **HDMI Video Outputs (and inputs)**
- **TV Tuner cards or cable cards to receive pay channels**
- **Hard drives for Audio/visual**
- **A Media player such as plex to stream entertainment, view phots, or listen to music**
- **Possible wireless connectivity**
- **Digital Video Recording for recording TV shows, transferring from cameras, store movies and media**
- **Maybe linux or an embedded version of Windows**
- **Optional gaming device**

**Home Servers:** These are computers used to store data, function as a web server, print server, or file server. They serve the purpose of whatever the consumer wants and can have the following.

- **Multiple Hard drives in a RAID array as well as SSDs**
- **1Gb/s NIC (Network Interface Card)**
- **Medium to large case**
- **Multiple processors and/or multiple cores in the processor**
- **Lots of RAM**
- **Various server applications**
- **Possible network attached storage**
- **Possible KVM Switch**

**Industrial Computers:** These are computers that are generally used for a singular purpose and have coverings as well as additional protections for whatever environment they are in. They may be shock resistant and generally cost more.

- **They meet the recommended hardware requirements for their applications**
- **Optional enclosures for wet, dry, or outdoor environments as well as additional filters and systems.**
- **Optional LCD enclosures**
- **Optional Enclosures for keyboards and input devices**
- **Optional privacy display screens**

**Mobile Computers:** These are computers such as laptops, ultrabooks, or tablets.

- **They have Sufficient RAM for requirements**
- **Generally have an SSD**
- **Compatible Smartphone**
- **May have a projector**
- **Possible Thermal printer**
- **Portable speakers and headphones with noise cancellation**

Be sure to know your requirements when designing a computer.

There are two things that can help you the EPEAT rating system in which it identifies products that have a green design.

**ENERGY STAR:** This is another program with strict energy efficiency standards that a product must meet to be ENERGY STAR compliant with the EPA.

## Motherboard and Associated Component Design

Consider the chipset and processor you are using and its feature set. Some technicians choose based on the chipset as it supports features they need or there are issues.

Determining the processor depends on architecture now, as well as cores, speed, power, price and various factors. The more cores and overall speed the higher the cost. You will also need more expensive and better cooling.

**Nanometers:** A measure in length at 1x10^-9 and the smaller the number the more transistors per nanometer in the processor. The faster it will be, the more expensive it will be, produce more heat, and has a lower tolerance in construction of the chip.

Memory also ties into the chipset and processor as they may only support certain speeds, voltages, and amounts. The amount may be limited by the motherboard.

When purchasing consider the following

- **Motherboard Form Factor**
- **Chipset (CPU Dependent)**
- **CPU**
- **CPU Size**
- **Motherboard Socket (CPU Dependent)**
- **Cooling**
- **Nanotechnology**
- **RAM**
- **Number of I/O ports**
- **UEFI and/or BIOS Features**

## Power Supply and Case Design

Power supplies all have different sizes, wattages, connectors, power efficiency, and sizes. You have to consider how many connectors connect to the same cable, if it is modular or semi-modular, if it has enough connectors for your needs, the mean time between failures, warranties, current protection, and amount of sound.

Cases also need fans for air flow and there are different size boards such as, E-ATX, ATX, Micro-ATX, BTX, ITX, mini-ITX, Flex-ATX and so on.

Some cases and fans may have air filters for air intakes, don't get them for exhaust. These must be cleaned to help against dust and other airborne particles.

## Storage Subsystem Design

Storage Subsystems consists of magnetic or flash technologies for internal or external drives.

When adding you must consider how long the customer is going to be storing the data, how much they need, and where they are storing it as well.

Consider looking at the connectivity, the amount of power, the technology, speed, buffers, and all sorts of things.

## An overview on troubleshooting

Always backup your data if possible since computers are bound to fail. Make sure to have documentation on your computer and uses your senses as well.

Step 1. Identify the problem

Step 2. Establish a theory of probable cause

Step 3. Test the theory to determine the cause

Step 4. Establish a plan of action to resolve the problem and implement the solution

Step 5. verify the full system functionality and, if applicable implement preventative measures.

Step 6. document findings, actions, and outcomes.

Do not assume anything going in. Ask users to re-create the problems.

Question users if anything has been changed. Use close-ended questions and verify the obvious conditions.

Back up data if possible and listen for noises and smells that make no sense.

Always verify full functionality.

# Questions

Based on the chapter, what are the three most important components to think about if you were building a computer for yourself? How about if you were building a computer for another family member?

For me this would be the CPU, Memory, and GPU as these components are a bulk of the power and cost. I think the same would apply to my other family members as business applications and creative media requires a lot of CPU, working memory, and a good GPU now.

Think back to the last time you had to troubleshoot a problem with your computer. What steps did you follow? Did you follow a different set of steps than the book recommends, and if so, do you think following the book's steps would have worked out better or worse?

I honestly cannot remember a time, but I did have to follow the same steps in the book and research how to resolve the problem. Following the books steps definitely does help as you are establishing what is going on and how to resolve it.