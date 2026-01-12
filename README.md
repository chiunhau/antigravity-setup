# Antigravity Workflow Setup
This is my Antigravity adaption of [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro), which enforces a PRP-first workflow integrated in Antigravity agent panel.

## Setup
1. Copy `.agent` and `PRPs` to your project root
2. (Optional) Modify the following files to adapt to your framework and preferences:
   - `PRPs/TEMPLATE.md` is the base template used for all generated PRPs
   - `.agent/workflows` contains the two workflows

## Generate and Execute a PRP
1. Describe your feature in `INITIAL.md`
2. Run `/generate-prp INITIAL.md` in Antigravity agent panel to generate a PRP, which will be saved in `PRPs/{feature-name}.md`
3. Run `/execute-prp PRPs/{feature-name}.md` in Antigravity agent panel to execute the PRP

## Tips
1. Feel free to modify the files if you find something is not working as expected
