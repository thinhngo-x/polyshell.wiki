## Motivation

We chose Challenge 31 - PolyShell because we find the core problem of approximating concave polygon shapes with simpler ones, while ensuring the original shape is entirely encompassed, incredibly interesting. It presents a unique algorithmic puzzle that immediately sparked our enthusiasm.

Our team is particularly passionate about resolving complex algorithmic problems, and the specific requirement of guaranteeing that the simplified polygon overestimates the original shape adds an intriguing constraint that sets it apart from standard line reduction algorithms like Ramer-Douglas-Peucker or Visvalingam-Whyatt. The fact that existing algorithms often struggle with this overestimation, especially for concave polygons, makes this a truly compelling challenge.

We are also highly motivated by the opportunity to focus on optimizing algorithms for efficient implementation. The challenge explicitly mentions the need for the algorithm to be very efficient, as shape extractions should take only a few seconds. This aligns perfectly with our interest in not just finding a solution, but finding a high-performing solution, which is further emphasized by the requirement to implement the final algorithm in Rust for high performance.

---

## Project Summary

A well-formatted version of our proposal is available on https://github.com/thinhngo-x/polyshell/wiki/Proposal/

A notebook to demonstrate the concept of our proposal is also available online https://github.com/thinhngo-x/polyshell

Our project aims to solve the problem of inefficient data retrieval in ECMWF's Polytope service when dealing with 2D polygons defined by a large number of vertices. Many existing line reduction algorithms cannot consistently overestimate the approximated shape, especially for concave polygons.

This issue is significant because retrieving complex 2D polygons can become very inefficient, potentially leading to long waiting times for users. Furthermore, the lack of guaranteed overestimation in current algorithms means that the Polytope service cannot assure users that all data points within their requested shape will be returned. This is a crucial requirement for the service.

The primary beneficiaries of our solution will be users of the ECMWF Polytope service who will experience more efficient and reliable retrieval of 2D polygon data. Additionally, ECMWF will benefit from a more scalable and performant Polytope service.

---

## Proposed Solution: Objectives & Goals

### What is your proposed solution, and how does it tackle the challenge?

Our proposed solution directly addresses the goals of **Challenge 31 - PolyShell**, which aims to develop a new line reduction algorithm capable of approximating concave polygon shapes with simpler polygons while ensuring the simplified polygon completely encompasses the original shape and maintains its overall form and concavities. The challenge notes that existing algorithms like the Ramer-Douglas-Peucker algorithm often fail to consistently over-estimate concave polygons, a critical requirement for ECMWF's Polytope service.

Our approach focuses on enhancing established line simplification algorithms, specifically the Ramer-Douglas-Peucker (RDP) algorithm and the Visvalingam-Whyatt (VW) algorithm, to meet these requirements. We will achieve this by identifying and preserving convex vertices of the input polygon. Convex vertices are crucial for defining the outer boundaries of a shape, and their removal can lead to the simplified polygon falling inside the original, violating the encompassing requirement.

To identify convex vertices, we will employ two geometric techniques:

*   The Shoelace Theorem: This formula can be used to calculate the signed area of a polygon. By applying it to triplets of consecutive vertices, we can determine the orientation at each vertex. For a polygon with a consistent winding order (either clockwise or counterclockwise), the sign of the signed area contributed by a triplet of vertices will be consistent for convex vertices and opposite for concave (reflex) vertices.
*   The cross product of the edge vectors: At each vertex, we can consider the two adjacent edges as vectors. The sign of the cross product of these vectors (in 2D, this simplifies to a scalar value) will indicate the turning direction at the vertex. Consistent turning directions along the boundary of a consistently oriented polygon signify convexity.

Once identified, these convex vertices will be marked for preservation and will not be removed by the underlying line reduction algorithm. The integration of this preservation mechanism will differ slightly for each base algorithm:

*   Ramer-Douglas-Peucker (RDP): This algorithm recursively divides the line segment between the first and last point and finds the point farthest from this segment. If this farthest point is marked as convex, our enhanced algorithm will always keep this point, regardless of whether its distance to the line segment is below the defined epsilon threshold. This ensures that significant convex features are retained, contributing to the encompassing property.
*   Visvalingam-Whyatt (VW): This algorithm iteratively removes points based on the area of the triangle formed by the point and its two neighbors, prioritizing the removal of points with the smallest area, which are deemed to have the least perceptual impact. In our enhanced VW algorithm, if the vertex associated with the smallest area triangle is marked as convex, it will not be removed. Instead, the algorithm will consider the next smallest area triangle associated with a non-convex vertex for potential removal. This modification ensures that the overall shape, particularly its convex hull, is better maintained, supporting the overestimation requirement. The protoype notebook provides a Python implementation of the base Visvalingam-Whyatt algorithm, which we can build upon.

To ensure both rapid development and high performance for integration into ECMWF's Polytope service, our implementation will follow a **two-stage approach**:

1.  **Python Prototype:** We will initially implement the enhanced RDP and VW algorithms, along with the convex vertex identification techniques, in **Python**. Python's clear syntax and the availability of geometric libraries make it ideal for rapid prototyping and testing the core logic of our approach. The notebook in our Github repo demonstrates the use of Python for a related line simplification algorithm (Visvalingam-Whyatt), confirming Python's suitability for this stage.
2.  **Rust Reimplementation:** Following successful validation of the prototype, we will reimplement the final algorithm in Rust and use PyO3 to create a Python package. Rust is a systems programming language known for its high performance, memory safety, and concurrency. This reimplementation is crucial to meet the challenge's efficiency requirement that shape extractions should take only a few seconds. Rust's performance characteristics will enable the Polytope service to efficiently process a large number of high-dimensional shapes. Additionally, developing in Rust will contribute to a more future-proof and maintainable codebase.

By integrating the preservation of convex vertices into the well-established RDP and VW algorithms and by adopting a two-stage implementation strategy utilizing Python for prototyping and Rust for the final, performant solution, our proposal directly addresses the core requirements of **Challenge 31 - PolyShell**. We aim to deliver an efficient algorithm that consistently generates simplified polygons that completely encompass the original shape while effectively maintaining its overall form and concavities.

### Key Objectives

*   **Implement an algorithm to identify convex vertices** using geometric methods like the Shoelace Theorem or cross product of edge vectors.
*   **Integrate the convex vertex identification** into both the Ramer-Douglas-Peucker (RDP) and Visvalingam-Whyatt (VW) line simplification algorithms **in Python**, ensuring these vertices are preserved during simplification.
*   **Reimplement the entire enhanced RDP and VW algorithms in Rust** to achieve high performance.
*   **Evaluate the algorithms on a large dataset** based on several metrics:
    *   **Runtime (efficiency)**, ensuring it remains within the target of a few seconds.
    *   **Number of reduced vertices (compression ratio)**, quantifying the simplification achieved.
    *   **Preservation of concavities** by comparing the number or area of concave regions or by assessing the encompassing property.
    *   Ensuring the **encompassing property** by verifying no original polygon points fall outside the simplified polygon.

## Expected outcomes

*   A **novel and efficient line reduction algorithm** designed to approximate concave polygons with simpler polygons, **consistently encompassing the original shape**.
*   A **guarantee that the simplified polygon will always completely encompass the original shape**, ensuring all requested data points are returned by the Polytope service.
*   An algorithm that **maintains the overall shape and concavities** of the input polygon.
*   **Implementation of the algorithm in both Python (for prototyping)** and **Rust (for high performance)**.
*   **Evaluation of the algorithm** based on runtime, number of reduced vertices, and preservation of concavities, including **verification of the encompassing property**.

---

## Methodology: Tools, Services, and Data

### Technologies, Programming Languages, Frameworks & Platforms

*   **Python** for initial **prototyping**, leveraging libraries like **Shapely** for geometric operations.
*   **Rust** for the final, high-performance **implementation**, possibly utilizing crates like **georust/geo** for geospatial primitives and algorithms.
*   **Pyo3** to create a Python package from a Rust implementation.
*   **Geometric methods** like the **Shoelace Theorem** or **cross product** for convex vertex identification.
*   Work with **polygon data structures** and **line reduction algorithms** (potentially based on **Ramer-Douglas-Peucker (RDP)** and **Visvalingam-Whyatt (VW)**).

### Data Sources

We will the data similar to the one [here](https://data.dtu.dk/articles/dataset/Shapefile_of_European_countries/23686383). This dataset contains polygon data representing geographical boundaries. While not explicitly stated as the primary dataset for the challenge in the initial description, such geographical polygon data, especially at high resolution, could serve as relevant test cases for the line reduction algorithms, particularly for evaluating their ability to handle complex, potentially concave shapes.

### Sharing outcomes

We plan to work on and open-source our entire project on GitHub. Technical documentation, including usage guides, will be provided in the repository. We will also summarize our findings, such as the benchmark of tabular models on our data, in a well-structured LaTeX report at the end of the project. Additionally, we will prepare presentations to share our results with the public in ECMWF meetings.