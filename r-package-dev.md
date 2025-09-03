# R Package Development Cheatsheet

This cheatsheet covers the essential commands and best practices for developing R packages.

## Package Structure

```
mypackage/
├── DESCRIPTION           # Package metadata
├── NAMESPACE            # Package namespace
├── R/                   # R source files
├── man/                 # Documentation
├── tests/               # Test files
│   ├── testthat/       # Unit tests
│   └── testthat.R      # Test runner
├── vignettes/          # Package vignettes
├── inst/               # Additional files
└── .Rbuildignore       # Files to ignore in build
```

## Creating a New Package

```r
# Using RStudio
File -> New Project -> New Directory -> R Package

# Using devtools/usethis
usethis::create_package("mypackage")
```

## Package Development Workflow

### Initialize Package

```r
# Create new package
usethis::create_package("mypackage")

# Initialize git repository
usethis::use_git()

# Add GitHub integration
usethis::use_github()
```

### Package Metadata (DESCRIPTION)

```r
# Update package metadata
usethis::use_description(
  fields = list(
    Title = "My Awesome Package",
    Description = "What the package does",
    `Authors@R` = 'person("Jane", "Doe", email = "jane@example.com", role = c("aut", "cre"))',
    License = "MIT + file LICENSE"
  )
)

# Add dependencies
usethis::use_package("dplyr")
usethis::use_package("ggplot2", "Suggests")
```

## Development Tools

### Documentation

```r
# Create function documentation
usethis::use_r("my_function")
# Then add roxygen2 comments in the R file

# Generate documentation
devtools::document()

# Create vignette
usethis::use_vignette("introduction")
```

### Testing

```r
# Initialize testing
usethis::use_testthat()

# Create test file
usethis::use_test("my_function")

# Run tests
devtools::test()
```

### Code Quality

```r
# Check package
devtools::check()

# Run linting
lintr::lint_package()

# Run code coverage
covr::package_coverage()
```

## Common Development Tasks

### Adding Data

```r
# Create data directory
usethis::use_data_raw()

# Add data to package
usethis::use_data(my_dataset)
```

### Adding Dependencies

```r
# Add package to Imports
usethis::use_package("dplyr")

# Add package to Suggests
usethis::use_package("testthat", "Suggests")

# Add package to Depends
usethis::use_package("ggplot2", "Depends")
```

### Version Control

```r
# Initialize git
usethis::use_git()

# Add GitHub integration
usethis::use_github()

# Add GitHub Actions
usethis::use_github_action()
```

## Building and Installing

```r
# Build package
devtools::build()

# Install package
devtools::install()

# Install from GitHub
devtools::install_github("username/mypackage")

# Install from local source
devtools::install_local("path/to/mypackage")
```

## Documentation Best Practices

### Function Documentation (roxygen2)

```r
#' Title of the function
#'
#' @description
#' Detailed description of what the function does.
#'
#' @param x Description of parameter x
#' @param y Description of parameter y
#' @return Description of return value
#' @examples
#' my_function(1, 2)
#' @export
my_function <- function(x, y) {
  # Function implementation
}
```

### Package Documentation

```r
#' @title Package Title
#' @name mypackage
#' @description
#' Detailed package description
#' @docType package
#' @keywords internal
"_PACKAGE"
```

## Testing Best Practices

### Writing Tests

```r
# test-my_function.R
test_that("my_function works correctly", {
  expect_equal(my_function(1, 2), 3)
  expect_error(my_function("a", "b"))
})
```

### Test Coverage

```r
# Run coverage report
covr::package_coverage()

# Generate coverage report
covr::report()
```

## Common Development Commands

```r
# Load all functions
devtools::load_all()

# Check package
devtools::check()

# Build documentation
devtools::document()

# Run tests
devtools::test()

# Build vignettes
devtools::build_vignettes()
```

## Best Practices

1. Use `usethis` functions for common tasks
2. Write tests for all functions
3. Document all exported functions
4. Use `roxygen2` for documentation
5. Keep DESCRIPTION file up to date
6. Use version control
7. Implement continuous integration
8. Follow the tidyverse style guide
9. Use `lintr` for code quality
10. Maintain good test coverage

## Troubleshooting

```r
# Clear R session
devtools::load_all()

# Rebuild package
devtools::clean_dll()
devtools::load_all()

# Check for common problems
devtools::check_rhub()
devtools::check_win_devel()
```

## Useful Development Tools

- `usethis`: Package development workflow
- `devtools`: Development tools
- `roxygen2`: Documentation
- `testthat`: Testing
- `lintr`: Code linting
- `covr`: Code coverage
- `pkgdown`: Documentation website
- `styler`: Code formatting
