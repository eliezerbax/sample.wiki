import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup } from '@angular/forms';
import { Selo } from '../models/selo';
import { Router } from '@angular/router'; // Importe o Router aqui

@Component({
  selector: 'app-selo-form',
  templateUrl: './selo-form.component.html',
  styleUrls: ['./selo-form.component.scss']
})
export class SeloFormComponent implements OnInit {
  seloForm: FormGroup; 

  constructor(private fb: FormBuilder, private router: Router) { // Injete o Router corretamente
    this.seloForm = this.fb.group({
      nome: [''],
      ano: [''],
      pais: [''],
      descricao: ['']
    });
  }

  ngOnInit(): void {
  }

  onSubmit(): void {
    const seloForm = this.seloForm;
  
    if (seloForm) {
      const novoSelo: Selo = {
        id: 0,
        nome: seloForm.get('nome')?.value || '',
        ano: seloForm.get('ano')?.value || 0, 
        pais: seloForm.get('pais')?.value || '',
        descricao: seloForm.get('descricao')?.value || ''
      };
  
      console.log(novoSelo);
    } else {
      console.error('this.seloForm is null');
    }
  }

  voltarParaListagem() {
    this.router.navigate(['/']); 
  }
}
