Most of the work left is in the “PortfolioService.java” file. I have already started converting methods that use JDBC to JPA. I have added the annotations to the Stock and Portfolio models. I have also injected a container-managed entity manager and have been using the @Transactional annotation to control transaction boundaries so we do not have to explicitly begin or commit the transactions. I have been going method by method and converting methods that use JDBC to use JPA instead. I have left //TODO comments above methods that still need work. Currently, I am working on the “getPortfolio” method. 


Environment:
 
On my “work-locally” branch: https://github.com/andrewdes/portfolio/tree/work-locally
ss the stock-trader app that I have modified so that I can run it locally. This is the stock trader app with some code commented out so that additional services don't need to be setup. I also commented out some of the security and jwt code. In addition, it has been setup to use Embedded Derby instead of DB2. You will have to manually download derby and update the path in the Dockerfile. I have been running the portfolio app in a docker container (mvn package, docker build, docker run). 
