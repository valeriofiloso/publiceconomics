# CLAUDE.md - AI Assistant Guide for Public Economics Repository

This document provides essential information for AI assistants working with this repository. It covers the codebase structure, development workflows, conventions, and guidelines to follow.

## Repository Overview

**Project Name:** publiceconomics
**Purpose:** Public economics research, analysis, and educational materials
**Status:** Initial setup phase

## Project Structure

```
publiceconomics/
├── CLAUDE.md          # This file - AI assistant guidelines
├── README.md          # Project documentation (to be added)
├── data/              # Datasets and data files (to be added)
├── src/               # Source code (to be added)
├── docs/              # Documentation (to be added)
├── notebooks/         # Jupyter notebooks for analysis (to be added)
├── tests/             # Test files (to be added)
└── scripts/           # Utility scripts (to be added)
```

## Development Guidelines

### General Principles

1. **Code Quality**: Write clean, well-documented code with clear variable names
2. **Documentation**: Include docstrings for functions and classes
3. **Reproducibility**: Ensure all analyses can be reproduced with provided data and code
4. **Version Control**: Make atomic commits with descriptive messages

### Coding Conventions

- **Python**: Follow PEP 8 style guidelines
- **R**: Follow tidyverse style guide conventions
- **JavaScript**: Follow ESLint recommended rules
- **Comments**: Use English for all comments and documentation

### Commit Message Format

```
<type>: <short description>

<optional body with more details>
```

**Types:**
- `feat`: New feature or functionality
- `fix`: Bug fix
- `docs`: Documentation changes
- `data`: Data additions or modifications
- `refactor`: Code refactoring
- `test`: Test additions or modifications
- `chore`: Maintenance tasks

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Documentation: `docs/<description>`
- AI-assisted work: `claude/<description>-<session-id>`

## Economics Domain Context

### Subject Areas

This repository may contain materials related to:

- **Tax Policy**: Analysis of taxation systems, tax incidence, optimal taxation
- **Public Expenditure**: Government spending, cost-benefit analysis
- **Welfare Economics**: Social welfare functions, redistribution
- **Public Goods**: Provision and financing of public goods
- **Fiscal Policy**: Government budgets, debt, deficits
- **Social Insurance**: Pensions, unemployment insurance, healthcare
- **Political Economy**: Voting, public choice theory

### Common Data Sources

When working with public economics data, consider these authoritative sources:

- OECD Statistics
- World Bank Open Data
- IMF Data
- National statistical agencies
- Academic datasets (IPUMS, Penn World Table, etc.)

### Key Methodologies

- Microsimulation models
- General equilibrium models
- Regression analysis
- Difference-in-differences
- Regression discontinuity
- Instrumental variables

## AI Assistant Guidelines

### Do's

1. **Verify Data Sources**: Always cite sources when referencing economic data
2. **Explain Methodology**: Clearly document analytical approaches
3. **Maintain Precision**: Use exact numbers and proper economic terminology
4. **Consider Context**: Account for institutional and historical context in analyses
5. **Test Code**: Ensure all code runs without errors before committing

### Don'ts

1. **Don't Fabricate Data**: Never create fictional economic statistics
2. **Don't Over-Simplify**: Avoid oversimplifying complex economic relationships
3. **Don't Ignore Assumptions**: Always state model assumptions explicitly
4. **Don't Skip Validation**: Always validate data and results
5. **Don't Make Political Claims**: Present analysis objectively without political bias

### Code Review Checklist

Before committing changes, verify:

- [ ] Code runs without errors
- [ ] All dependencies are documented
- [ ] Data sources are cited
- [ ] Variable names are descriptive
- [ ] Comments explain non-obvious logic
- [ ] Results are reproducible

## Dependencies

### Expected Tools (to be configured)

- **Python 3.x**: Core programming language
  - pandas, numpy: Data manipulation
  - matplotlib, seaborn: Visualization
  - statsmodels, scipy: Statistical analysis
  - jupyter: Interactive notebooks

- **R** (optional): Statistical analysis
  - tidyverse: Data manipulation
  - ggplot2: Visualization

### Installation (to be added)

```bash
# Python dependencies
pip install -r requirements.txt

# R dependencies
Rscript install_packages.R
```

## Testing

### Running Tests (to be configured)

```bash
# Python tests
pytest tests/

# R tests
testthat::test_dir("tests/")
```

### Test Coverage

Aim for comprehensive test coverage of:
- Data loading and cleaning functions
- Statistical calculations
- Model implementations
- Utility functions

## Common Tasks

### Adding New Analysis

1. Create a new notebook or script in the appropriate directory
2. Document data sources and methodology
3. Include unit tests for custom functions
4. Update relevant documentation
5. Commit with descriptive message

### Updating Data

1. Document the data source and retrieval date
2. Validate data integrity
3. Update any dependent analyses
4. Commit data changes separately from code changes

### Documentation Updates

1. Keep README.md current with project status
2. Update this CLAUDE.md when conventions change
3. Maintain inline documentation in code

## Troubleshooting

### Common Issues

**Issue**: Missing dependencies
**Solution**: Run `pip install -r requirements.txt` or equivalent

**Issue**: Data file not found
**Solution**: Check data paths and ensure data files are in the correct location

**Issue**: Version conflicts
**Solution**: Use virtual environments to isolate dependencies

## Contact and Resources

### Project Maintainer

- Repository Owner: valeriofiloso

### Useful Links

- [OECD iLibrary](https://www.oecd-ilibrary.org/)
- [World Bank Data](https://data.worldbank.org/)
- [IMF Data](https://data.imf.org/)
- [NBER Working Papers](https://www.nber.org/papers)

---

## Changelog

### Version 1.0.0 (2026-01-12)
- Initial CLAUDE.md created
- Established project structure template
- Defined coding conventions and guidelines
- Added economics domain context

---

*This document should be updated as the repository evolves and new conventions are established.*
