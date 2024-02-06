<div class="table-container">
    <button class="btn btn-primary" (click)="toggleFormulario()">
        <span class="icon">+</span>
        {{ mostrarFormulario ? 'Cancelar' : 'Novo' }}
    </button>
    <table class="custom-table">
        <thead>
            <tr>
                <th>Nome</th>
                <th>Descrição</th>
                <th>Pontuação Inicial</th>
                <th>Pontuação Final</th>
                <th>Ações</th>
            </tr>
        </thead>
        <tbody>
            <tr *ngFor="let selo of selos">
                <td>{{ selo.nome }}</td>
                <td>{{ selo.descricao }}</td>
                <td>{{ selo.pontuacaoInicial }}</td>
                <td>{{ selo.pontuacaoFinal }}</td>
                <td>
                    <button class="btn btn-action" (click)="editarSelo(selo.id)">Editar</button>
                </td>
            </tr>
        </tbody>
    </table>
</div>

<div class="formulario" *ngIf="mostrarFormulario">
    <!-- Seu formulário aqui -->
</div>
