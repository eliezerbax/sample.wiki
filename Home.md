/* Estilo para o container */
.container {
    max-width: 400px;
    margin: 0 auto;
    padding: 20px;
    background-color: #fff;
    border-radius: 5px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  }
  
  /* Estilo para o formulário */
  .form {
    display: flex;
    flex-direction: column;
  }
  
  /* Estilo para os campos de entrada */
  .form-field {
    margin-bottom: 16px;
  }
  
  /* Estilo para os botões */
  .btn-cadastrar {
    background-color: #0078d4;
    color: #fff;
    font-weight: 600;
    transition: background-color 0.3s ease;
  
    &:hover {
      background-color: #005a9e;
    }
  }
  
  /* Estilo para os rótulos dos campos de entrada */
  .mat-label {
    font-weight: 600;
    color: #333;
  }
  
  /* Estilo para os campos de entrada */
  .mat-input-element {
    border: 1px solid #ddd;
    border-radius: 5px;
    padding: 10px;
    font-size: 16px;
    background-color: #fff;
    color: #333;
  
    &:focus {
      outline: none;
      border-color: #0078d4;
    }
  }
  
  /* Estilo para a borda do campo de entrada ao passar o mouse */
  .mat-form-field-underline.mat-focused {
    background-color: transparent;
    border-color: #0078d4;
  }
  