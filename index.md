---
layout: default
title: Home
permalink: /
---

<style>
/* =========================================================
   Publications
   ========================================================= */

@media (min-width: 1024px) {
  .hero {
    height: clamp(250px, 18vw, 400px);
    background-size: cover;
    background-position: center 40%;
  }
}

/* ======================================================
   Publications
   ====================================================== */

.publications-section {
  margin-top: 2.4rem;
  margin-bottom: 3rem;
}

.publications-heading {
  margin-bottom: 1.5rem;
}

.publications-note {
  font-size: 0.82em;
  font-weight: normal;
  font-style: italic;
}

.publication-list {
  margin: 0;
  padding-left: 2.2rem;
}

.publication-list > li {
  margin-bottom: 1.45rem;
  padding-left: 0.35rem;
  line-height: 1.55;
}

.publication-entry {
  display: block;
}

.publication-authors,
.publication-title,
.publication-journal,
.publication-status {
  display: inline;
}
.publication-title {
  font-weight: 400 !important;
}

.publication-me {
  font-weight: 700;
}

.publication-journal {
  font-weight: 700;
  font-style: italic;
}

.publication-status {
  white-space: nowrap;
}


.publication-entry a,
.publication-entry a:link,
.publication-entry a:visited {
    display: block;
    margin-top: 0.25rem;

    color: #996515 !important;

    font-size: 0.98em;
    text-decoration: none !important;
}

.publication-entry a:hover,
.publication-entry a:focus {
    color: #7A5A00 !important;
    text-decoration: underline !important;
}


.publication-link:focus {
  color: #8E6F3E;
  text-decoration: underline;
}

@media (max-width: 700px) {
  .publication-list {
    padding-left: 1.7rem;
  }

  .publication-list > li {
    padding-left: 0.15rem;
    margin-bottom: 1.3rem;
  }
}
</style>



<div class="profile-layout">

  <div class="profile-left">
    <img
      class="profile-image"
      src="{{ '/assets/images/profile.jpg' | relative_url }}"
      alt="BongSeok Kim"
    >

    <div class="profile-caption">
      BongSeok Kim
    </div>
  </div>

  <div class="profile-right">

    <h1 class="profile-name">
      BongSeok Kim
    </h1>

    <div class="profile-position">
      Ph.D. Student<br>
      School of Mechanical Engineering<br>
      Purdue University
    </div>

    <div class="profile-details">

      <strong>Research Areas</strong><br>
      Scientific Machine Learning<br>
      Multiscale Physics<br>
      Uncertainty Quantification<br>
      Computational Mechanics

      <br><br>

      <strong>Email:</strong>
      <a href="mailto:kim4853@purdue.edu">
        kim4853@purdue.edu
      </a>

      <br>

      <strong>Affiliation:</strong><br>
      School of Mechanical Engineering<br>
      Purdue University<br>
      <strong>Office:</strong> ME 3016<br>
      585 Purdue Mall<br>
      West Lafayette, IN 47907, USA

    </div>

    <div class="profile-links">

      <a href="mailto:kim4853@purdue.edu">
        Email
      </a>

      <a href="https://scholar.google.com/citations?user=W_HjkfwAAAAJ&hl=en">
        Google Scholar
      </a>

      <a href="">
        GitHub
      </a>

    </div>

  </div>

</div>


<hr class="main-divider">


<div class="wide-content">

  <section class="biography-section">

    <h2>Biography</h2>


<p>
  BongSeok Kim is a Ph.D. student in the School of Mechanical Engineering
  at Purdue University, advised by Prof. Guang Lin in the Department
  of Mathematics and the School of Mechanical Engineering, and Prof.
  Li Qiao in the School of Aeronautics and Astronautics.
</p>

<!-- <p>
His research lies at the intersection of machine learning, computational science, and applied mathematics, with a focus on developing methodologies for efficient, reliable, and scalable scientific computation.
His current research spans scientific machine learning, multiscale physics, uncertainty quantification, and computational mechanics.
He is interested in the mathematical foundations of scientific computing, particularly properties such as entropy stability, hyperbolicity, and conservation, and in incorporating these structures into learning algorithms.
He also uses molecular dynamics (MD) simulations to study molecular interactions. He then uses machine learning to connect molecular behavior to continuum models of fluid flow.
More broadly, his goal is to develop AI + computational methods that use high-performance computing to advance large-scale simulation, digital twins, and the modeling of complex physical systems.
</p> -->

<p>
His research lies at the intersection of machine learning, computational science, and applied mathematics.
He develops scientific machine learning methods that preserve fundamental mathematical and physical properties, including hyperbolicity, entropy stability, and conservation laws.
His research spans kinetic equations, multiscale physics, uncertainty quantification, and computational mechanics.
He also combines molecular dynamics simulations with machine learning to bridge molecular interactions and continuum descriptions of fluid flow.
More broadly, his goal is to advance the mathematical foundations of AI for science and enable reliable, scalable simulations of complex physical systems through high-performance computing.
</p>





  </section>


  <section>

    <h2>Education</h2>

    <ul class="degree-list">

      <li>
        Ph.D. Student, School of Mechanical Engineering,
        Purdue University, USA (2025–Present)
      </li>

      <li>
        M.S., Department of Aerospace Engineering,
        Pusan National University, Republic of Korea
      </li>

      <li>
        B.S., Department of Aerospace Engineering,
        Pusan National University, Republic of Korea
      </li>

    </ul>

  </section>


  <section>

    <h2>Research Interests</h2>

    <ul class="research-list">

      <li>
        Scientific Machine Learning
      </li>

      <li>
        Machine Learning for Partial Differential Equations
      </li>

      <li>
        Data-Driven Physics Discovery
      </li>

      <li>
        Uncertainty Quantification
      </li>

      <li>
        Computational Multiscale Physics &amp; Mechanics
      </li>

    </ul>

  </section>


  <section class="publications-section">

    <h2 class="publications-heading">
      Publications:
      <span class="publications-note">
        (* denotes corresponding author)
      </span>
    </h2>

    <ol class="publication-list">

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Jiahao Zhang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “Weak-form evolutionary Kolmogorov–Arnold Networks for solving
            partial differential equations,”
          </span>

          <span class="publication-journal">
            Computer Methods in Applied Mechanics and Engineering,
          </span>

          <span class="publication-status">
            458, 119065, 2026
          </span>

          
          <a
            class="publication-link"
            href="https://doi.org/10.1016/j.cma.2026.119065"
          >
          https://doi.org/10.1016/j.cma.2026.119065
          </a>
          
        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Shinseong Kang, and Kyunghoon Lee*,
          </span>

          <span class="publication-title">
            “Component-based wing structure reconfiguration and analysis
            on the fly,”
          </span>
          <span class="publication-journal">
            Aerospace Science and Technology,
          </span>
          <span class="publication-status">
            151, 109238.
          </span>

          <a
            class="publication-link"
            href="https://doi.org/10.1016/j.ast.2024.109238"
          >
          https://doi.org/10.1016/j.ast.2024.109238
          </a>

        </div>
      </li>


      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            Suman Chakraborty,
            <span class="publication-me">BongSeok Kim (co-1st author)</span>,
            and Li Qiao*,
          </span>

          <span class="publication-title">
            “Molecular Dynamics Investigation of Mass Transport during
            Evaporation for the Binary System of n-Dodecane and Nitrogen,”
          </span>

          <span class="publication-journal">
            The Journal of Physical Chemistry B,
          </span>

          <span class="publication-status">
            1520-6106, 2026
          </span>

          <a
            class="publication-link"
            href="https://doi.org/10.1021/acs.jpcb.6c00493"
          >
          https://doi.org/10.1021/acs.jpcb.6c00493
          </a>
        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>, Heesung Lee
            and Kyunghoon Lee*,
          </span>

          <span class="publication-title">
            “Structural Design Optimization of a Launch Vehicle Propellant
            Tank using Kriging,”
          </span>

          <span class="publication-journal">
            Journal of the Korean Society for Aeronautical & Space Sciences,
          </span>

          <span class="publication-status">
            336, 120196.
          </span>

          <a
            class="publication-link"
            href="10.5139/JKSAS.2025.53.10.1027 "
          >
          10.5139/JKSAS.2025.53.10.1027 
          </a>
         </div>
      </li>


      <li>
        <div class="publication-entry">

          <span class="publication-authors">
            Dayoung Kang, Shinseong Kang, <span class="publication-me">BongSeok Kim</span>
            and Kyunghoon Lee*,
          </span>

          <span class="publication-title">
            “Condition-based fatigue life monitoring of a high-pressure
            hydrogen storage vessel using a reduced basis digital twin,”
          </span>

          <span class="publication-journal">
            Engineering Structures,
          </span>

          <span class="publication-status">
            336, 120196.
          </span>

          <a
            class="publication-link"
            href="https://doi.org/10.1016/j.engstruct.2025.120196"
          >
          https://doi.org/10.1016/j.engstruct.2025.120196
          </a>
        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Johannes Krotz, Dinshaw S. Balsara, Ryan G. McClarren,
            Jiahao Zhang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “A Hyperbolic Neural Closure for M1 Radiation Transfer,”
          </span>

          <span class="publication-journal">
            Computer Methods in Applied Mechanics and Engineering,
          </span>

          <span class="publication-status">
            Under Review (July 2026).
          </span>

          <a
            class="publication-link"
            href="arXiv:2607.10364"
          >
          arXiv:2607.10364
          </a>

        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Jiahao Zhang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “BEKAN: Boundary condition-guaranteed evolutionary
            Kolmogorov–Arnold networks with radial basis functions for
            solving PDE problems,”
          </span>

          <span class="publication-journal">
            Mathematics and Computers in Simulation, 
          </span>

          <span class="publication-status">
            Under Review (July 2026).
          </span>

          
          <a
            class="publication-link"
            href="arXiv:2510.03576"
          >
          arXiv:2510.03576
          </a>

        </div>
      </li>




      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            Amirhossein Mollaali, <span class="publication-me">BongSeok Kim</span>, Christian Moya,
            and Guang Lin*,
          </span>

          <span class="publication-title">
            “pADAM: A Plug-and-Play All-in-One Diffusion Architecture
            for Multi-Physics Learning,”
          </span>

          <span class="publication-journal">
            Nature npj Artificial Intelligence,
          </span>

          <span class="publication-status">
            Accepted (November 2026).
          </span>

          <a
            class="publication-link"
            href="arXiv:2603.16757"
          >
          arXiv:2603.16757
          </a>
        </div>
      </li>



      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Haoyang Zhang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “Active Learning with Bayesian Multi-Fidelity Laplace Neural Operators for Oscillatory Parametric PDEs,”
          </span>

          <span class="publication-journal">
            Journal of Computational Physics,
          </span>
          <span class="publication-status">
            Under review
          </span>
                    <a
            class="publication-link"
            href="arXiv:2502.00550v2"
          >
          arXiv:2502.00550v2
          </a>
        </div>
      </li>




      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Suman Chakraborty, Gary Huang, Mehek Mathur, and Li Qiao*,
          </span>

          <span class="publication-title">
            “Symbolic Machine Learning for Vapor–Liquid Equilibrium
            Prediction in C<sub>x</sub>–N<sub>2</sub> Binary Mixtures,”
          </span>
          <span class="publication-journal">
            Machine Learning with Applications,
          </span>
          <span class="publication-status">
            26, 101063
          </span>
                  <a
            class="publication-link"
            href="https://doi.org/10.1016/j.mlwa.2026.101063"
          >
          https://doi.org/10.1016/j.mlwa.2026.101063
          </a>

        </div>
      </li>


    <h2 class="publications-heading">
    Preprints Submitted to Journals
    </h2>
  
        <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Jiahao Zhang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “Machine Learning Moment Closure for the Boltzmann Transport Equation: Enforcing Hyperbolicity,”
          </span>
                    <a
            class="publication-link"
            href="https://arxiv.org/abs/2611.14894"
          >
          arXiv:2611.14894
          </a>
        </div>
      </li>

              <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>, Guang Lin*,
          </span>

          <span class="publication-title">
            “Machine Learning Moment Closure for the Radiative Transfer Equation: Enforcing Hyperbolicity and Wave-Speed Bounds,”
          </span>
                    <a
            class="publication-link"
            href="https://arxiv.org/abs/2612.02853"
          >
          arxiv.org/abs/2612.02853
          </a>
        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Jiahao Zhang, Yueqi Wang, and Guang Lin*,
          </span>

          <span class="publication-title">
            “Lego-Diffusion: Compositional Structure-Preserving Generative Operators for Multiphysics PDEs from Sparse Observations”
          </span>
                    <a
            class="publication-link"
            href="https://arxiv.org/abs/2612.04622"
          >
          arxiv.org/abs/2612.04622
          </a>
        </div>
      </li>

            <li>
        <div class="publication-entry">
          <span class="publication-authors">
            Haoguang Wang,
            <span class="publication-me">BongSeok Kim</span>,
            Christian Moya, and Guang Lin*,
          </span>

          <span class="publication-title">
            “MoE-DeepMONet: A mixture-of-experts deep operator network for multi-operator learning of partial differential equations with conformalized uncertainty quantification”
          </span>

          <!-- <span class="publication-journal">
            Journal of Computational Physics (Under Review)
          </span> -->

          <a
            class="publication-link"
            href="https://arxiv.org/abs/2612.10672"
          >
            arxiv.org/abs/2612.10672
          </a>
        </div>
      </li>

      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            Jiyong Kwon,
            <span class="publication-me">BongSeok Kim</span>,
            and Guang Lin*,
          </span>

          <span class="publication-title">
            “FAST-DeepONet: Factor-Augmented Branch Representations for High-Dimensional PDE Inputs in the Small-Sample Regime”
          </span>

          <!-- <span class="publication-journal">
            Journal of Computational Physics (Submitted)
          </span> -->

          <a
            class="publication-link"
            href="https://arxiv.org/abs/2608.15408"
          >
            arxiv.org/abs/2608.15408
          </a>
        </div>
      </li>



    <h2 class="publications-heading">
    Manuscripts in Preparation
    </h2>
    
      <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Suman Chakraborty, Li Qiao*
          </span>

          <span class="publication-title">
            “Effects of Thermal Fluctuations and Molecular Orientation on Interfacial Structure and Mass Transfer in n-Dodecane Using MD Simulations”
          </span>

          <span class="publication-journal">
            
          </span>
          <span class="publication-status">
            
          </span>
        </div>
      </li>

            <li>
        <div class="publication-entry">
          <span class="publication-authors">
            <span class="publication-me">BongSeok Kim</span>,
            Suman Chakraborty, Guang Lin*, Li Qiao*
          </span>
          <span class="publication-title">
            “MD-Informed Machine Learning Closure for Transcritical and Supercritical Flows”
          </span>

          <span class="publication-journal">
            
          </span>
          <span class="publication-status">
            
          </span>
        </div>
      </li>

    </ol>

  </section>




<section class="publications-section">

  <h2 class="publications-heading">
    Conferences
  </h2>

  <ol class="publication-list">
<li>
  <div class="publication-entry">

    <span class="publication-authors">
      <span class="publication-me">BongSeok Kim</span>,
      Johannes Krotz, Dinshaw S. Balsara, Ryan G. McClarren,
      Jiahao Zhang, and Guang Lin,
    </span>

    <span class="publication-title">
      “Hyperbolic Neural Closure for Kinetic Transfer Equations,”
    </span>

    <span class="publication-journal">
      SIAM Great Lakes Section Meeting (GLSIAM) 2026,
    </span>

    <span class="publication-status">
      Purdue University, West Lafayette, Indiana, USA,
      September 2026. Oral Presentation.
    </span>

  </div>
</li>
    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Johannes Krotz, Dinshaw S. Balsara, Ryan G. McClarren,
          Jiahao Zhang, and Guang Lin,
        </span>

        <span class="publication-title">
          “Symmetrizable Hyperbolic Neural Closure for M1 Radiation Transfer,”
        </span>

        <span class="publication-journal">
          SIAM Annual Meeting 2026,
        </span>

        <span class="publication-status">
          Cleveland, Ohio, USA, July 2026. Oral Presentation.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          Suman Chakraborty,
          <span class="publication-me">BongSeok Kim</span>,
          and Li Qiao,
        </span>

        <span class="publication-title">
          “Molecular Dynamics Investigation of Transcritical Mass Transport
          during Evaporation of n-Dodecane in Nitrogen,”
        </span>

        <span class="publication-journal">
          International Conference of Fluid Dynamics 2025,
        </span>

        <span class="publication-status">
          Sendai, Japan, November 2025. Oral Presentation.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Component-Based Aircraft Wing Reconfiguration and Structural
          Response Prediction on the Fly,”
        </span>

        <span class="publication-journal">
          Asian Congress of Structural and Multidisciplinary Optimization,
        </span>

        <span class="publication-status">
          May 2024. Oral Presentation.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          Dayoung Kang,
          <span class="publication-me">BongSeok Kim</span>,
          and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Reliability-based Design Optimization of a Hydrogen Storage
          Vessel Using Rapid yet Accurate Structural Analysis,”
        </span>

        <span class="publication-journal">
          The Society for Aerospace System Engineering 2024 Spring Conference,
        </span>

        <span class="publication-status">
          May 2024.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Static condensation reduced basis element analysis of an aircraft
          wing structure with applications,”
        </span>

        <span class="publication-journal">
          The Korean Institute of Military Science and Technology
          2023 Spring Conference,
        </span>

        <span class="publication-status">
          June 2023.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Linear elastostatic analysis of a wing structure via static
          condensation reduced basis element method,”
        </span>

        <span class="publication-journal">
          Korean Society for Industrial and Applied Mathematics
          2023 Spring Conference,
        </span>

        <span class="publication-status">
          May 2023.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Rapid yet accurate linear elastostatic analysis of an aircraft
          wing structure and its applications,”
        </span>

        <span class="publication-journal">
          The Society for Aerospace System Engineering
          2023 Spring Conference,
        </span>

        <span class="publication-status">
          May 2023.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Rapid and accurate large-scale structural analysis by a static
          condensation reduced basis element method: application to aircraft
          wing structural analysis,”
        </span>

        <span class="publication-journal">
          The Korean Society of Mechanical Engineers 2022 Fall Conference,
        </span>

        <span class="publication-status">
          November 2022.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Component library-based reconstruction of an aircraft wing
          structure and a rapid yet accurate structural analysis,”
        </span>

        <span class="publication-journal">
          The Korean Society for Aeronautical and Space Sciences
          2022 Fall Conference,
        </span>

        <span class="publication-status">
          November 2022.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Rapid yet accurate elastostatic analysis of a large-scale structure:
          application to an aircraft wing structure,”
        </span>

        <span class="publication-journal">
          The Korean Institute of Military Science and Technology
          2022 Spring Conference,
        </span>

        <span class="publication-status">
          June 2022.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Rapid yet accurate elastostatic analysis and geometric
          parameterization of an aircraft wing structure,”
        </span>

        <span class="publication-journal">
          The Korean Society of Mechanical Engineers 2022 Spring Conference,
        </span>

        <span class="publication-status">
          May 2022.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “A static condensation reduced basis element method applied to
          the linear elastostatic analysis of an aircraft wing structure,”
        </span>

        <span class="publication-journal">
          Computational Structural Engineering Institute of Korea
          2022 Spring Conference,
        </span>

        <span class="publication-status">
          April 2022.
        </span>

      </div>
    </li>


    <li>
      <div class="publication-entry">

        <span class="publication-authors">
          <span class="publication-me">BongSeok Kim</span>,
          Shinseon Kang, and Kyunghoon Lee,
        </span>

        <span class="publication-title">
          “Rapid yet accurate linear elastostatic analysis of an aircraft
          wing structure,”
        </span>

        <span class="publication-journal">
          The Korean Society for Aeronautical and Space Sciences
          2022 Spring Conference,
        </span>

        <span class="publication-status">
          April 2022.
        </span>

      </div>
    </li>

  </ol>

<section>
  <h2>Reviewer</h2>

  <ul class="research-list">
    <li>
      <i>Mathematics and Computers in Simulation</i>, 2026
    </li>
  </ul>
</section>

</section>


  <section>

    <h2>News</h2>

    <table class="news-table">

          <tr>
        <td class="news-date">
          November 2026
        </td>

        <td>
          Our paper
          <i>“Symbolic Machine Learning for Vapor–Liquid Equilibrium
            Prediction in C<sub>x</sub>–N<sub>2</sub> Binary Mixtures”</i>
          is accepted at
          <i>
            Machine Learning with Applications
          </i>.
        </td>
      </tr>

      <tr>
        <td class="news-date">
          July 2026
        </td>

        <td>
          Our paper
          <i>“A Hyperbolic Neural Closure for M1 Radiation Transfer”</i>
          is currently under review at
          <i>
            Computer Methods in Applied Mechanics and Engineering
            (CMAME)
          </i>.
        </td>
      </tr>


      <tr>
        <td class="news-date">
          July 2026
        </td>

        <td>
          Our paper
          <i>
            “pADAM: A Plug-and-Play All-in-One Diffusion Architecture
            for Multi-Physics Learning”
          </i>
          is under revision at
          <b><i>Nature npj Artificial Intelligence</i></b>.
        </td>
      </tr>


      <tr>
        <td class="news-date">
          July 2026
        </td>

        <td>
          Presented our work on hyperbolic neural closure at the
          <i>SIAM Annual Meeting 2026</i>,
          in the minisymposium
          <i>
            “Stochastic and Data-Driven Modeling: Computational Methods
            for Moment Models in Radiative Transfer and Kinetic Theory”
          </i>,
          Cleveland, Ohio, USA.
        </td>
      </tr>


      <tr>
        <td class="news-date">
          June 2026
        </td>

        <td>
          Our molecular dynamics paper was accepted for publication in
          <i>The Journal of Physical Chemistry B</i>.
        </td>
      </tr>


      <tr>
        <td class="news-date">
          May 2026
        </td>

        <td>
          Our paper on Weak-Form Evolutionary Kolmogorov–Arnold Networks
          was accepted by
          <i>
            Computer Methods in Applied Mechanics and Engineering
            (CMAME)
          </i>.
        </td>
      </tr>


      <tr>
        <td class="news-date">
          November 2025
        </td>

        <td>
          Presented our work on molecular dynamics simulations of
          transcritical mass transfer at the
          <i>International Conference of Fluid Dynamics 2025 (ICFD 2025)</i>,
          Sendai, Japan.
        </td>
      </tr>

    </table>

  </section>

</div>