1. Physical quantities and units 
    - **SI base units** 
        
        ![[截屏2025-11-17 下午5.40.06.png]]
    - Derived units 
        ![[截屏2025-12-07 下午10.03.10.png]]
    - Prefixes
        
        ![[截屏2025-11-17 下午5.42.13.png]]
    - Reasonable estimates
    - Scalars & vectors
        - *scalar*
            
            a quantity has magnitude only
            
        - *vector*
            
            a quantity has magnitude and direction
            
    - Errors of measurement
        - **systematic errors**
            - all readings to be greater or smaller than the true value by the same amount
            - can’t be reduced by averaging the results from repeated measurements
        - **random errors**
            - readings fluctuate above or below/scatter about the actual value
            - can be reduced by averaging the results from repeated measurements
    - *Accuracy*
        
        how close a measurement is close to its true value 
        
    - *Precision*
        
        the closeness among measured values
        
    - Uncertainty
        
        $$
        \text{Absolute uncertainty: }x \pm \Delta x \\
        \frac{\Delta x}{x} \text{ gives the fractional uncertainty, }
        \text{Recording this ratio as a percentage}\\ \text{number gives the percentage uncertainty} 
        $$
        
        $$
         \begin{aligned}
        &\text{Addition:} & S &= A + B &\Rightarrow \quad \Delta S &= \Delta A + \Delta B \\
        &\text{Subtraction:} & D &= A - B &\Rightarrow \quad \Delta D &= \Delta A + \Delta B \\
        &\text{Multiplication:} & P &= AB &\Rightarrow \quad \frac{\Delta P}{P} &= \frac{\Delta A}{A} + \frac{\Delta B}{B} \\
        &\text{Division:} & Q &= \frac{A}{B} &\Rightarrow \quad \frac{\Delta Q}{Q} &= \frac{\Delta A}{A} + \frac{\Delta B}{B} \\
        &\text{Power \& Roots:} & P &= A^m B^n \cdots &\Rightarrow \quad \frac{\Delta P}{P} &= |m| \frac{\Delta A}{A} + |n| \frac{\Delta B}{B} + \cdots
        \end{aligned}
        $$
        
2. Kinematics
    - *distance*(scalar)
        
        the length of actual path
        
    - *speed*(scalar)
        
        the rate of change of distance
        
    - *displacement*(vector)
        
        straight line distance moved in a specific direction (between start and finish positions)
        
    - *velocity*(vector)
        
        the rate of change of displacement 
        
    - *acceleration*(vector)
        
        the rate of change of velocity 
        
    
    $$
    
    \begin{aligned}
    v &= u + at \\
    s &= ut + \frac{1}{2}at^2 \\
    v^2 &= u^2 + 2as \\
    s &= \frac{u + v}{2}t \\
    s &= vt - \frac{1}{2}at^2
    \end{aligned}
    $$
    
3. Dynamics
    - **Newton’s first law**(inertia)
        
        an object continues in its state of rest or uniform motion at constant velocity if there is no resultant force acting
        
    - **Newton’s second law**(force)
        - momentum(vector)
            
            the product of mass and velocity
            
        
        the resultant force on the body is proportional/equal to **the rate of change of momentum** of the body. (The resultant force and the change in momentum are in the same direction.
        $$\begin{gathered} F =\frac{d\mathbf{p}}{dt} = \frac{d(\mathbf{mv})}{dt} = \frac{d\mathbf{m}}{dt}\times \mathbf{v} + \frac{d\mathbf{v}}{dt}\times \mathbf{m} \\\text{when the mass is constant: }\frac{d\mathbf{m}}{dt} = 0 \rightarrow F = \frac{d\mathbf{v}}{dt}\times \mathbf{m} = \mathbf{ma}\\ ^*\text{when the velocity is constant: }\frac{d\mathbf{v}}{dt} = 0 \rightarrow F = \frac{d\mathbf{m}}{dt}\times \mathbf{v}\end{gathered}$$
        ![[IMG_0774.jpeg]]
    - **Newton’s third law**(interactive forces)
        
        If an object exerts a force on another object, then the other object must exert a force back, that is opposite in direction and equal in magnitude, of the same type.
        
    - *Principle of momentum conservation*
        
        for any closed system where net external force is zero, the **total** momentum of the system remains constant
        
    - Elastic collision
        $$
        \begin{aligned}&m_1 u_1 + m_2 u_2 = m_1 v_1 + m_2 v_2 \\&\Rightarrow m_1 (u_1 - v_1) = m_2 (v_2 - u_2) \quad \text{(1)} \\\\&\frac{1}{2} m_1 u_1^2 + \frac{1}{2} m_2 u_2^2 = \frac{1}{2} m_1 v_1^2 + \frac{1}{2} m_2 v_2^2 \\&\Rightarrow m_1 (u_1^2 - v_1^2) = m_2 (v_2^2 - u_2^2) \quad \text{(2)} \\\\&m_1 (u_1 - v_1)(u_1 + v_1) = m_2 (v_2 - u_2)(v_2 + u_2) \quad \text{(3)} \\\\&\text{ (1) }\rightarrow \text {(3)：} \\&(u_1 + v_1) = (v_2 + u_2) \\&\Rightarrow u_1 - u_2 = v_2 - v_1 \\&\Rightarrow v_2 - v_1 = -(u_1 - u_2)\end{aligned}
        
        $$
        
4. Turning effects and equilibrium of forces
    - **Moment**(vector: clockwise/anticlockwise)
        
        the product of the force and the perpendicular distance from the pivot to the line of action
        
    - **Torque of a couple**(vector: clockwise/anticlockwise)
        
        the product of one force in the couple and the perpendicular distance between the pair
        
    - *Centre of gravity*
        
        a point at which the entire weight of an object is **considered** to act
        
    - Equilibrium
        - No resultant force in any direction
            
            then no translational movement
            
        - No resultant moment about any point
            
            then no rotational movement
             
            >Principle of moments: When an object is in equilibrium, the sum of clockwise moments about a point is equal to the sum of the anticlockwise moments about the same point.
    
5. Work, energy and power
    - *Work*(scalar)
        
        the product of the force and the displacement moved out in the direction of the force
        
    - *Power*(scalar)
        
        work done per unit time
        
    - Energy(scalar)
        - **Kinetic energy**
            
            the energy possessed by an object due to its motion
            
        - **Potential energy**
            
            stored energy available to do work
            
            - *Gravitational potential energy*
                
                the energy possessed by a body due to its position(of a mass) in a gravitational field
                
        - ==Thermal energy==
            
            work done by friction
            
        - **Conservation of energy**
            
            energy cannot be created or destroyed, but can only transform from one form into another while the total amount is always constant
            
    - *Work-energy theorem*
        
        the change in the total energy of an object equals the net work done by all external forces
        
    - Efficiency
        
        $$
         \text{efficiency} = \frac{\text{useful energy output}}{\text{total energy input}} \times 100\%
        $$