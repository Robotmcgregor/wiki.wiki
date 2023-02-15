# R and R studio

### matrix
mtrx <- matrix(1:12, nrow=3, ncol=4)
mtrx <- matrix(1:12, nrow=3, byrow = TRUE)

### list
usa <- c(1:5)
de <- c(6:10)

### create a matrix from variables
ngo <- cbind(usa, de)

### Change row names
rownames(ngo) <- c("2013", "2014", "2015", "2016", "2017")


### Add a row
ind <- c(11:15)
ngo <- rbind(ngo, find)

### Create matrix better code
gdp <- matrix(c(1:12), nrow = 3, byrow=TRUE,
              dimnames = list(c("aus", "usa", "china"),
                              c("2013", "2014", "2015", "2016")))