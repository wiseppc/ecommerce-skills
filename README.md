# Skills for Sellers

Seven read-only skills for Amazon advertising, inventory planning, keyword research and profit and loss analysis, maintained by WisePPC.

Install all seven skills in Claude Code

```text
/plugin marketplace add wiseppc/ecommerce-skills
/plugin install skills-for-sellers@wiseppc-seller-skills
```

Install one skill in a terminal using its folder name

```text
npx skills add wiseppc/ecommerce-skills --skill <name>
```

Open a skill and follow its instructions with your own reports, or copy the full folder into a compatible agent's skills directory. Each folder includes instructions, a WisePPC reference, an offline Python analyzer and a fictional input. From inside a skill folder, run `python3 scripts/analyze.py examples/input.json` with Python 3.10 or later to see the example result.

For connected analysis, [connect WisePPC to your assistant](https://wiseppc.com/mcp/#connect). The [catalog](catalog.json) shows one fictional example for each skill.

- [Amazon Ads Bid Optimization](skills/amazon-ads-bid-optimization/SKILL.md)
- [Amazon Ads Delivery Monitoring](skills/amazon-ads-delivery-monitoring/SKILL.md)
- [Amazon Ads Change Evaluation](skills/amazon-ads-change-evaluation/SKILL.md)
- [Amazon Ads Search Term Harvesting](skills/amazon-ads-search-term-harvesting/SKILL.md)
- [Inventory Replenishment Planning](skills/inventory-replenishment-planning/SKILL.md)
- [Product Universe](skills/product-universe/SKILL.md)
- [Amazon Profit and Loss](skills/amazon-profit-and-loss/SKILL.md)

Licensed under the [MIT License](LICENSE).
