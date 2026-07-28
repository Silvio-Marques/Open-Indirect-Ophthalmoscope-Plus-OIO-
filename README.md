# Open Portable Retinograph (OPR)

**Development of an Open-Source Portable Raspberry Pi-Based Retinograph for Retinal Image Acquisition and Automated Retinopathy Screening**

---

# Authors

## Developed by

**Silvio Marques**  
Federal Institute of Pernambuco (IFPE)

## Advisors

- Tiago Lima (IFPE)
- Helio Bentzen (IFPE)
- David Ribeiro (IFPE)

## Institution

Federal Institute of Pernambuco (IFPE)  
Campus Palmares – Maker Laboratory  
Brazil

---

# About the Project

The **Open Portable Retinograph (OPR)** is an open-hardware research project dedicated to the development of a portable, low-cost retinal imaging device capable of acquiring retinal fundus images using commercially available components and additive manufacturing.

The project combines:

- 3D-printed mechanical structures;
- Raspberry Pi embedded computing;
- Commercial optical components;
- Open-source software;
- Modular architecture for future Artificial Intelligence integration.

The primary objective is to democratize retinal imaging technologies by providing a platform that is affordable, reproducible, and suitable for scientific research, education, and technological development.

---

# Project Heritage

The **Open Portable Retinograph (OPR)** is a continuation and evolution of the **Open Indirect Ophthalmoscope (OIO)** project.

The OIO demonstrated that ophthalmic instruments could be developed following the principles of Open Hardware, making retinal examination technologies more accessible through additive manufacturing and open documentation.

Building upon that work, the OPR extends the concept toward a dedicated portable retinograph by introducing:

- A redesigned optical-mechanical architecture;
- Digital retinal image acquisition;
- Raspberry Pi-based embedded computing;
- Wireless operation;
- Remote web interface;
- Platform prepared for embedded Artificial Intelligence.

The OIO project served as an important conceptual and technical foundation for the development of the OPR.

**Open Indirect Ophthalmoscope (OIO)**

https://www.instructables.com/Open-Indirect-Ophthalmoscope-OIO/

---

# Motivation

Conventional retinal imaging devices are often expensive, limiting their availability in educational institutions, research laboratories, and healthcare centers with limited resources.

The Open Portable Retinograph seeks to reduce these barriers by providing an open-source, low-cost, and reproducible alternative that can support future developments in teleophthalmology and AI-assisted retinal screening.

---

# Objectives

- Develop an open-source portable retinograph
- Reduce the cost of retinal imaging systems
- Facilitate replication by researchers and institutions
- Support education in biomedical engineering and ophthalmology
- Enable future embedded Artificial Intelligence applications
- Encourage collaborative Open Hardware development

---

# License

This project is distributed under the **MIT License**.

All CAD files, source code, technical documentation, electronic schematics, and computational models may be freely used, modified, and redistributed under the terms of the MIT License.

---

# Disclaimer

This equipment is intended exclusively for:

- Research
- Education
- Technological development

The prototype **is not certified for clinical use** and must not be used for medical diagnosis without approval from the appropriate regulatory authorities.

---

# Software Ecosystem

The platform was designed with a modular architecture that enables integration with different Artificial Intelligence systems.

## OpenDR

Automated Diabetic Retinopathy Screening System

Repository

https://github.com/heliobentzen/openDR

### Features

- Automatic retinal image acquisition
- TensorFlow Lite inference
- Grad-CAM visualization
- Report generation
- Automated diabetic retinopathy classification
- Browser-based interface

---

## Glaucoma AI

Deep Learning-based glaucoma screening system.

Demo

https://huggingface.co/spaces/tiagopessoalim/glaucoma

### Applications

- Automated glaucoma screening
- Diagnostic second opinion
- Research platform

---

# Version

Current Version

**v1.0.0 — Functional Prototype**

---

# Version 1.0 Highlights

- Complete mechanical architecture
- Fully parametric CAD project
- Raspberry Pi 4 embedded platform
- M12 camera integration
- Optical system based on a 20D condensing lens
- First-surface mirrors
- High-power LED illumination
- TPU facial support
- Web-based remote control
- Wi-Fi communication
- Real-time retinal image acquisition
- Laboratory validation

---

# Main Features

## Mechanical Structure

- Complete CAD design
- Modular construction
- Fully 3D-printed housing
- Adjustable focus mechanism
- TPU facial support

---

## Optical System

- 20D condensing lens
- First-surface mirrors
- M12 imaging lens
- Adjustable optical alignment
- Internal anti-reflective coating

---

## Hardware

- Raspberry Pi 4
- Camera Module
- High-power LEDs
- Rechargeable battery
- Wi-Fi communication

---

## Software

- Remote image acquisition
- Live image preview
- Browser-based interface
- Image storage
- Smartphone compatibility
- Computer compatibility

---

# Prototype Specifications

| Feature | Value |
|----------|------:|
| Development Time | 5 months |
| Weight | ~800 g |
| Estimated Cost | US$491 |
| Structure | PLA + TPU + MDF |
| Communication | Wi-Fi |
| User Interface | Web |
| Battery Life | ~40 minutes |
| Boot Time | ~2 minutes |
| Simultaneous Devices | 2 |

---

# Repository Structure

```text
OpenPortableRetinograph/
│
├── hardware/
│   ├── CAD models
│   ├── STL files
│   ├── Technical drawings
│   ├── Bill of Materials (BOM)
│   ├── Assembly instructions
│   └── Optical components
│
├── software/
│   ├── Raspberry Pi applications
│   ├── Web interface
│   ├── Camera control
│   ├── Image processing
│   └── Future AI modules
│
├── images/
│   ├── Prototype photographs
│   ├── CAD renderings
│   ├── Experimental setup
│   └── Sample retinal images
│
├── docs/
│   ├── Technical documentation
│   ├── Assembly guide
│   ├── User manual
│   └── Scientific publications
│
└── README.md
```

As the project evolves, additional modules and documentation will be incorporated.

---

# Current Development Status

| Module | Status |
|------------------------------|:------:|
| Mechanical Design | ✅ |
| CAD Modeling | ✅ |
| Optical Design | ✅ |
| 3D Printing | ✅ |
| Raspberry Pi Integration | ✅ |
| Embedded Software | ✅ |
| Web Interface | ✅ |
| Retinal Image Acquisition | ✅ |
| Optical Bench Validation | ✅ |
| AI Integration |  |
| Clinical Validation |  |

---

# Future Work

- Optical optimization
- Miniaturized second-generation prototype
- TensorFlow Lite deployment
- Automated retinal segmentation
- Embedded retinopathy screening
- Mobile application
- Clinical validation
- Open Hardware publication
- Community contributions

---

# Acknowledgments

The authors gratefully acknowledge the Federal Institute of Pernambuco (IFPE), the Maker Laboratory at Campus Palmares, and all collaborators who contributed to this project.

Special recognition is given to the **Open Indirect Ophthalmoscope (OIO)** project, whose open-hardware philosophy, documentation, and optical concepts provided the foundation and inspiration for the development of the Open Portable Retinograph.

The authors also thank:

- The Raspberry Pi Foundation
- The OpenCV community
- The Open Hardware community
- Contributors to open-source scientific software

---

# Citation

If you use this project in academic research, please cite the corresponding publication when available.

---

# Contact

**Silvio Marques**

Email

smxj@discente.ifpe.edu.br

GitHub

https://github.com/Silvio-Marques/OpenPortableRetinograph
