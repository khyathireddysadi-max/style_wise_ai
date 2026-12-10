STYLE WISE AI — Breaking the Fashion Industry Loops
AI-Powered Sustainable and Circular Fashion Ecosystem
Tagline: STYLE SMARTER. LIVE BETTER. WASTE LESS.
STYLE WISE AI is a portable, full-stack sustainable and circular fashion platform that unites AI-guided fashion discovery, Smart Digital Wardrobe management, neighborhood Local Shops, and post-purchase resale, repair, and recycling loops with personal fashion finance analytics (Style Impact).
Core Modules & Capabilities
Implemented Today (Local Runtime & Standalone Web App)
Seven-Role Ecosystem & Strict RBAC: CUSTOMER, ONLINE_SELLER, BRAND_ADMIN, LOCAL_SHOP_OWNER, REPAIR_PARTNER, RECYCLING_PARTNER, and PLATFORM_ADMIN, enforced with PBKDF2-HMAC-SHA256 password hashing and HttpOnly session cookies.
Smart Digital Wardrobe & Outfit Timetable: Upload and organize owned garments across six live statuses (Available, Planned, Washing, With Friend, Under Repair, Stored Away) with Daily, Weekly, and Monthly outfit planning.
Smart Cart & Order Care: Unified cart, delivery tracking, shared wishlists, complaint & refund workflows, and an AI Buy Advisor.
AI Size Finder (Rule-Based Estimate): Manual measurement inputs and camera-guided estimates tailored to Slim, Regular, and Relaxed fit preferences (is_estimate: true).
AI Fashion Intelligence & Event Planner: 19-brand explorer, fashion terminology assistant (local fallback + optional Gemini API), and wardrobe-first event outfit planning.
AI Fashion Design Studio & Virtual Try-On (Canvas): HTML5 Layer Canvas Editor, parametric collar/sleeve/fabric controls, and photo composite preview.
Color Combination Analyzer: 10-point color harmony rubric with improvement suggestions.
Sustainable Marketplace, Local Shops & Circular Care: Multi-category listings, nearby Local Shop discovery with pricing and shop improvement insights, Resale & Return workflows, Repair Partner bookings, and Recycling Partner intakes.
Style Impact Analytics: Live ownership counts, gross vs. net spending (net of refunds and resale), online vs. local shop channel charts (Chart.js), heuristic spending forecasts, and recorded circular actions.
Planned Cloud Integrations (Require External API Keys / Hosting)
Live LLM Fashion Chat: Activates when GEMINI_API_KEY (or OPENAI_API_KEY) is configured.
Live AI Garment Image Generation: Activates when IMAGE_GEN_API_KEY is configured.
Pose-Aware Virtual Try-On: Activates when VIRTUAL_TRY_ON_API_URL and VIRTUAL_TRY_ON_API_KEY are configured.
Cloud Database & Payments: PostgreSQL via Prisma migrations (51 models, 9 enums) and live payment/courier gateways.
Project Structure
