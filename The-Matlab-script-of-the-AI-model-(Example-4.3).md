```matlab
%global parameters
global mu gamma beta N nu sigma rho np ns;
np=5;ns=2;
mu=repmat([0.000365 0.00137],np,1);
gamma=repmat([0.25 0.233],np,1);
beta=repmat([0 0.21;0 0.42],[1 1 np]);
sigma=repmat([0.5 0.67],np,1);
nu=repmat(0.00274,np,ns);
N=repmat([500 5000],np,1);
I=zeros(np,ns);p=1;k=2;I(p,k)=10;%initial number of infected birds
S=N-I;
E=zeros(np,ns);
R=zeros(np,ns);
map = [0 1 0 1 1;1 0 1 1 1;0 1 0 1 0;1 1 1 0 0;1 1 0 0 0];
rho=cat(3,map*0.03,map*0.1);
tMax=500.0;%for solving the equations
options=[];
S = reshape(S,[1 ns*np]);
E = reshape(E,[1 ns*np]);
I = reshape(I,[1 ns*np]);
R = reshape(R,[1 ns*np]);
[T,Y]=ode45(@rightSideAIModel,[0 tMax],[S E I R],options);
%generate curves for the compartments
res=zeros(length(T),2);
res(:,1)=sum(Y(:,2*np*ns+1:2*np*ns+5),2);
res(:,2)=sum(Y(:,2*np*ns+6:3*np*ns),2);
plot(T,res');
legend('Human','Bird');
xlabel('Time');
ylabel('Total Infectious');

function res=rightSideSEIRSInfluenza(t, compartments)
global mu gamma beta N nu sigma rho np ns;
np=5;ns=2;
S=reshape(compartments(1:np*ns),[np ns]);
E=reshape(compartments(np*ns+1:2*np*ns),[np ns]);
I=reshape(compartments(2*np*ns+1:3*np*ns),[np ns]);
R=reshape(compartments(3*np*ns+1:end),[np ns]);
lambda=zeros(np,ns);
for p=1:np
    for k=1:ns
        lambda(p,k)=sum(beta(k,:,p).*I(p,:)./N(p,:));
    end
end
deltaS = zeros(np,ns);
deltaI = zeros(np,ns);
deltaE = zeros(np,ns);
deltaR = zeros(np,ns);
for k=1:ns
   deltaS(:,k)=rho(:,:,k)*S(:,k)-sum(rho(:,:,k))'.*S(:,k);
   deltaE(:,k)=rho(:,:,k)*E(:,k)-sum(rho(:,:,k))'.*E(:,k);
   deltaI(:,k)=rho(:,:,k)*I(:,k)-sum(rho(:,:,k))'.*I(:,k);
   deltaR(:,k)=rho(:,:,k)*R(:,k)-sum(rho(:,:,k))'.*R(:,k);
end
dSdt = mu.*N + nu.*R - lambda.*S - mu.*S + deltaS;
dEdt = lambda.*S - sigma.*E - mu.*E + deltaE;
dIdt = sigma.*E - gamma.*I - mu.*I + deltaI;
dRdt = gamma.*I - mu.*R - nu.*R + deltaR;
dSdt = reshape(dSdt,[1 ns*np]);
dEdt = reshape(dEdt,[1 ns*np]);
dIdt = reshape(dIdt,[1 ns*np]);
dRdt = reshape(dRdt,[1 ns*np]);
res = [dSdt dEdt dIdt dRdt]';
```

![Dynamics obtained from applying RK4 Solver on the AI model](https://lh5.googleusercontent.com/-zhJVdblR_Fs/V0LLTuOdu8I/AAAAAAAACWw/ECKlfZoRWuYCdPufC4EFq4pt98hWb79TgCL0B/w510-h384-no/AI_deterministic.png)