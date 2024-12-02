<html>
<body>
<!--StartFragment--><h1>Chapter 3. On the Motherboard</h1>
<p>Sunday, September 8, 2024</p>
<p>4:11 PM</p>
<h2>What is on the motherboard?</h2>
<p>The motherboard holds the main components of the electronics on the computer and focuses on connecting devices to different parts of the computer such as the CPU to the memory or Random Access Memory.</p>
<p>There are also various expansion ports and this is dependent on the form factor of the motherboard.</p>
<h3>Heart of the Motherboard</h3>
<p>At the heart of the motherboard is the Central Processing Unit (CPU) that may be built off an 4-bit, 8-bit, 16-bit, 32-bit, or 64-but architecture</p>
<p>The CPU is responsible for executing all instructions, calculations and coordinates all inputs and outputs. Each motherboard is made for specific type or family of chips depending on the chipset.</p>
<p>The manufacturers today are Intel, Motorola, VIA, Samsung, NVIDIA, TMSC, Qualcomm, and AMD. AMD and Intel focus mostly on x86 - x64 CISC based processors while others focus on RISC based processors with lower power consumption.</p>
<p>Processors come in a variety of different speeds and most today are measured in gigahertz though they used to be measured in kilohertz, megahertz, and even hertz.</p>
<p>One gigahertz is one billion cycles per second and the original standard developed by International Business Machines Corporation was the IBM PC with an off the shelf Intel processor that ran at 4.77 MHz known at as the 8088 a 16 bit processor with an 8 bit bus.</p>
<h3><em>Buses</em></h3>
<p>All processors are binary and run on ones and zeroes and the electronic lines around are called the bus. The ones inside the CPU are called <strong>the Internal Data Bus</strong> or system bus.</p>
<p>One of the earliest 16 bit processors with a 16 bit bs is the intel 8086 and those 16 lines carry 16  bits on the internal data bus. Exterior communication between devices is done on the <strong>External Data bus</strong> which may also be known as the frontside bus or system bus</p>
<h3><em>ALUs</em></h3>
<p>An ALU, also known as the arithmetic logic unit is located inside the central processing unit and is responsible for all calculations and comparison logic that the computer needs. It may also be responsible for floating point calculations.</p>
<p>The ALU is responsible for connecting the registers (internal processor memory), control unit, and internal bus. The control unit coordinates all internal activities in the processor.</p>
<p>The I/O unit manages all data entering and leaving the processor. The registers in the CPU are a high-speed storage area and is extremely limited due to high cost.</p>
<p>Keep in mind the larger the bus the better the performance as there is more space for individual bits.</p>
<h3><em>Pipelines</em></h3>
<p>Processors are complex and have a ton of circuitry to make them operate quickly and efficiently. One thing they have are pipelines. Pipelines can break the tasks into multiple tasks or work on the tasks in different orders, or even have the processes work in parallel.</p>
<p>Processors can have a different number of pipelines depending on its operations. Such as how integers may have more than floating-point numbers which are numbers that can include a decimal point.</p>
<h3>Speeding up a Processor: Not always a Good Thing.</h3>
<p>Most processors have the speed indicated on them or have a model with a specification sheet about its operating frequency. Processors do not always use the maximum speed as they do have thermal maximums and it is also done to save power.</p>
<p>A program can also tell you the maximum speed that the processor can operate at, or that much speed is not required. Another reason may be the bus width or the amount of RAM installed.</p>

Term | Explanation
-- | --
Clock or Clock Speed | The speed of the processors internal clock currently measured in gigahertz
Bus Speed | The speed at which data is delivered when a particular bs on the motherboard is being used
Front Side Bus | The speed between the CPU and some of the motherboard components. This is also known as the speed of the motherboard and is measured in megatransfers per second, or MT/s.


<p>System performance generally relies on efficiency and system design. It is best to consider what applications you are using. You need more RAM for publishing than word processing.</p>
<h3>Clocking</h3>
<p>The motherboard generates clock signals to control the transfers of 1 and 0's to and from the processor and is generally illustrated by a sine way since one clock cycle is from one point on the since way to next same one only later in time.</p>
<p>Older CPUs you had to wait per clock cycle to send data while today technology means you can send it multiple times.</p>
<h3>Threading</h3>
<p>Today's modern processors are made up of threads and a thread is a small piece of an application process that can be handled by an operating system. Threads can share resources with other threads and multithreading helps keep the line moving by letting other threads execute some code.</p>
<p>Intel's Hyper-Threading allows for a singular processor to handle two separate sets of instructions simultaneously. It makes it look like there are multiple processors or multiple cores to the computer.</p>
<p>Hyperthreading can be disabled.</p>
<h3>Connecting to the processor</h3>
<p>Accessing L2 Cache and motherboard components was a bottleneck due to the same bus being used to communicate with ram and other motherboard components, however a dual independent bus was introduced with a front side and back side bus.</p>
<p>While CPU speed is important Bus speed is as well if your bus speed is slow so are a lot of other processes as this tells your CPU how fast it can communicate with motherboard components.</p>
<p>To keep costs low for the motherboard manufacturers such as AMD have implemented Direct Connect to allow each of the processors main cores to connect directly to RAM, other motherboard components such as expansion slots, and other processor cores in a bus called HyperTransport</p>
<h3>Multi-Core Processors</h3>
<p>Originally processors had a singular core on the die for processing all information however, this has changed and multi-core processors are mainstream now.</p>
<p>Most CPUs today are at least quad-core or above and are essentially four CPUs in one unit</p>
<p>Early single core and dual core processors looked at memory through a memory controller but this is no longer true as they are integrated into the processor.</p>
<p>Multi-core processing allows for multiple instructions to be computed simultaneously and has improved exponentially.</p>
<h3>Graphics Processing Unit (GPU)</h3>
<p>This can either help or be a bottleneck. In the last few years there have been processors with GPUs built in for basic applications to assist with graphics.</p>
<p>Drawing graphics is complex and older machines always required dedicated hardware for it and you can still get this for more intensive applications.</p>
<p>GPUs are very different from CPUs as they contain hundreds if not thousands of smaller core processors that can increase system performance in graphics or for other applications as well. They have smaller instruction sets and are not inherently good at CISC based tasks.</p>
<p>Computers can have multiple GPUs.</p>
<h3>Virtualization</h3>
<p>Multiple processor cores means you can virtualize. Virtualization is having one or two virtual machines on the same computer.</p>
<p>This can be accomplished through software such as Oracle VM VirtualBox, Microsoft Hyper-V, and VMWare Workstation. This allows for multiple operating systems to work at the same time without each having knowledge of each other.</p>
<p>This was done so legacy software can continue to run since it would be cheaper to virtualize.</p>
<p>Some virtualization is not freeware so be careful.</p>
<h3>Intel Processors</h3>
<p>Intel has a family of processors called the core and core ultra series consisting of the i9, i7, i5, and i3 processors. There is also the regular, Xeon, and the Atom.</p>
<p>Although the book mentions Celeron and Pentium these lines have been discontinued since the books publication.</p>
<h3>CPU Sockets</h3>
<p>Processors all have to go into a socket those could be a pin grid array (PGA), which is when rows of holes around a square socket are placed evenly.</p>
<p>Staggered pin grid array (SPGA) which has staggered holes so more pins can be inserted.</p>
<p><strong>Plastic Pin Grid Array</strong></p>
<p><strong>Micro Pin Grid Array</strong></p>
<p><strong>Flip Chip Ball Grid Array</strong></p>
<p><strong>Land Grid Array</strong></p>
<h3>AMD Processors</h3>
<p>The book is far out of date here. The FX, Phenom II, Athlon II, Sempron, A-series, and Turion II have all been discontinued replaced with Ryzen, EPYC and just Athlon.</p>
<p>Processors sockets are also called zero insertion force (ZIF) sockets and come in different sizes.</p>
<p>This was not always the case as you used to have to slam them in.</p>
<h3>Processor Cooling</h3>
<p>All CPUs require cooling today. They require a heatsink which is a block of metal made of aluminum or cooper with metal fins at the top transfer the most heat away and has a fan or AIO attached to it or a liquid cooling system.</p>
<p>Between the heatsink and the CPU is a thermal pad or paste to provide uniform heat dispersion since nothing is machined perfectly.</p>
<p>Liquid cooling is a bit different since the liquid needs to be refilled and is released from the system.</p>
<p>A heat pipe is a metal tube used to transfer heat away from an electronic component with a wick inside of it.</p>
<p>Passive cooling is mainly reserved for mobile or embedded devices and involves no fans and a heatsink to disperse heat.</p>
<p>One problem with thermal paste and pads is that they can turn to glue if they are not reapplied.</p>
<h2>Expansion Slots</h2>
<p>An expansion slot is used to add adapters or devices to the motherboard these can be sound cards, graphics cards, network adapters, or storage.</p>
<p>There have been different standards overtime such as ISA, EISA, MCA, VESA, AGP, various other proprietary ones belonging to Tandy, HP, Amstrad, and other companies.</p>
<p>Some computers may have a riser board depending on their form factor in which expansion adapters are placed at a 90 degree angle according to the form factor of the case and motherboard.</p>
<h3>PCI (Peripheral Component Interconnect)</h3>
<p>Not used as much anymore due to limitations  in speed and bus. This came in four varieties 32-bit 33Mhz, 32-bit 66MHz, 64-bit 33Mhz, and 64-bit 66MHz</p>
<p>PCI-X Improved upon this and allowed faster speeds and is backwards compatible.</p>
<p>A PCI Bridge controls these.</p>
<h3>PCIe (Peripheral Component Interconnect Express)</h3>
<p>Replacing the PCI, PCI-X, and AGP standards is PCIe and there are various versions of it.</p>
<p>Version 1.0 operating at 2.5 GT/s or 250MB/s</p>
<p>Version 2.0 at 5GT/s or 500 MB/s</p>
<p>Version 3.0 at 8 GT/s or 1 GB/s</p>
<p>Version 4.0 at 16 GT/s or 2 GB/s</p>
<p>PCI was half-duplex and bidirectional but PCIe is full-duplex and bidirectional which means it can send and receive at the same time and speed.</p>
<h3>Chipsets</h3>
<p>The principal chips on a motherboard that work in conjunction with the processor and allow for certain features on your computers.</p>
<p>These are usually made by Intel and AMD and are a square integrated circuit that looks similar to the processor but is soldered to the motherboard with a heatsink over it.</p>
<p>They usually pair with a processor since they have features that go together.</p>
<h3>Types of Motherboards</h3>
<p>Motherboards have different form factors and most commonly they are ATX which is advanced technology extended.</p>
<p>There are different types and have different features according to size, needs, and manufacturer.</p>
<p>For ATX there is Micro-ATX, EATX, FlexATX, ATX, WATX, Nano-ATX, pico-ATX, and mobileATX)</p>
<p>A smaller form factor is ITX and has mini-ITX, nano-ITX and pico-ITX there are other form factors such as NLX and LPX as well.</p>
<h3>When Upgrading and Replacing Motherboards</h3>
<p>Ask yourself questions and make a list of what is needed and what is wanted and if it is worth it.</p>
<!-- notionvc: 8b5e768a-a27c-4215-a921-fa9138e64993 --><!--EndFragment-->
</body>
</html>