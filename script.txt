// =============================================
// 1. TYPED TITLE EFFECT (index.html hero)
// =============================================
const typedTitle = document.getElementById('typed-title');
if (typedTitle) {
    const text = 'REYSUME';
    let i = 0;
    function typeWriter() {
        if (i < text.length) {
            typedTitle.textContent += text.charAt(i);
            i++;
            setTimeout(typeWriter, 150);
        }
    }
    typeWriter();
}

// =============================================
// 2. SKILL TAG TOOLTIP on click
// =============================================
const skillTags = document.querySelectorAll('.skill-tag[data-info]');
const tooltip = document.getElementById('skill-tooltip');

skillTags.forEach(tag => {
    tag.addEventListener('click', function () {
        if (tooltip) {
            tooltip.textContent = this.getAttribute('data-info');
            tooltip.classList.remove('hidden');
            setTimeout(() => tooltip.classList.add('hidden'), 3000);
        }
    });
});

// =============================================
// 3. SCROLL FADE-IN for sections
// =============================================
const fadeSections = document.querySelectorAll('.fade-in-section');

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
        }
    });
}, { threshold: 0.1 });

fadeSections.forEach(section => observer.observe(section));

// =============================================
// 4. BACK TO TOP BUTTON
// =============================================
const backToTop = document.getElementById('back-to-top');

window.addEventListener('scroll', () => {
    if (backToTop) {
        if (window.scrollY > 300) {
            backToTop.classList.add('show');
        } else {
            backToTop.classList.remove('show');
        }
    }
});

if (backToTop) {
    backToTop.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
    });
}

// =============================================
// 5. HAMBURGER MENU for mobile nav
// =============================================
const hamburger = document.getElementById('hamburger');
const navLinks = document.querySelector('.nav-links');

if (hamburger) {
    hamburger.addEventListener('click', () => {
        navLinks.classList.toggle('open');
    });
}

// =============================================
// 6. ACCORDION for experience items
// =============================================
const accordionHeaders = document.querySelectorAll('.accordion-header');

accordionHeaders.forEach(header => {
    header.addEventListener('click', function () {
        const body = this.nextElementSibling;
        const icon = this.querySelector('.accordion-icon i');
        const isOpen = body.classList.contains('open');

        // Close all open accordions first
        document.querySelectorAll('.accordion-body.open').forEach(b => {
            b.classList.remove('open');
            b.previousElementSibling.querySelector('.accordion-icon i').classList.remove('fa-chevron-up');
            b.previousElementSibling.querySelector('.accordion-icon i').classList.add('fa-chevron-down');
        });

        // Open clicked one if it was closed
        if (!isOpen) {
            body.classList.add('open');
            icon.classList.remove('fa-chevron-down');
            icon.classList.add('fa-chevron-up');
        }
    });
});

// =============================================
// 7. FILTER BUTTONS for experience page
// =============================================
const filterButtons = document.querySelectorAll('.filter-btn');
const experienceCards = document.querySelectorAll('[data-category]');

filterButtons.forEach(btn => {
    btn.addEventListener('click', function () {
        filterButtons.forEach(b => b.classList.remove('active'));
        this.classList.add('active');

        const filter = this.getAttribute('data-filter');

        experienceCards.forEach(card => {
            if (filter === 'all' || card.getAttribute('data-category') === filter) {
                card.style.display = 'block';
            } else {
                card.style.display = 'none';
            }
        });
    });
});