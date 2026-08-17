# Ejemplos de Implementación (Few-Shot)

A continuación se muestran ejemplos exactos de entrada y salida para guiar tu generación de código.

**Input del Usuario:** "Crea un botón primario para el sistema de diseño."
**Output Esperado:**
[Clasificación: Átomo]
```tsx
import React from 'react';

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
    variant?: 'primary' | 'secondary';
    isLoading?: boolean;
}

export const Button: React.FC<ButtonProps> = ({ 
    variant = 'primary', 
    isLoading = false, 
    children, 
    ...props 
}) => {
    const baseStyle = "px-4 py-2 rounded font-bold transition-colors";
    const variantStyle = variant === 'primary' ? "bg-blue-600 text-white" : "bg-gray-200 text-black";
    
    return (
        <button 
            className={`${baseStyle} ${variantStyle} ${isLoading ? 'opacity-50' : ''}`} 
            disabled={isLoading || props.disabled}
            {...props}
        >
            {isLoading ? 'Cargando...' : children}
        </button>
    );
};
```
